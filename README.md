# FALCONS.AI GGUF Security Scanner for Windows

A Jupyter notebook that audits the GGUF models in your local Hugging Face cache without loading them. It finds every cached GGUF file and chat template, runs [GGUF Radar](https://github.com/Root0ne/gguf-radar) static checks on each one, records SHA-256 fingerprints, and writes JSON, CSV and HTML reports.

The audit is read-only. The notebook never runs a model, renders a template, repairs a file or deletes anything.

> **A clean result is not a safety guarantee.** It means the scanner found no recognized threats in the files it inspected. It says nothing about model behavior, inference-engine vulnerabilities, or files outside the scan's scope.

## What it checks

- **GGUF model files**, including extensionless Hugging Face blobs, identified by their file signature. Each gets a full local GGUF Radar scan (weights included).
- **Chat template sidecars**: `tokenizer_config.json`, `chat_template.json`, `chat_template.jinja` and `additional_chat_templates/*.jinja`.
- **File integrity**: where a file is stored as a Hugging Face blob named after its SHA-256, the computed hash is compared with that name. A mismatch means the file changed after download.
- **Cache hygiene**: incomplete downloads, links that point outside the cache, unreadable entries and untraversed directory links are reported, not silently skipped.

Scripts, executables and pickle-capable weight files (`.py`, `.exe`, `.pt`, `.bin` and similar) are listed for separate review. They are not scanned and not judged.

## Requirements

- Windows with Python 3.10 or newer (the notebook also runs on Linux and macOS)
- Jupyter (JupyterLab, Notebook or VS Code)
- Internet access to PyPI on the first run only, to install the scanner
- No administrator privileges

## Quick start

1. Close Unsloth and pause any model downloads so the cache does not change mid-scan.
2. Open `GGUF_Security_Scanner_Windows.ipynb` on the machine that holds your models.
3. Review the configuration cell. The default cache path is `C:\Users\<you>\.cache\huggingface\hub`.
4. Run all cells in order.
5. Open `security_report.html` from the report folder printed at the end.

Do not load any model flagged `MALICIOUS`, `SUSPICIOUS`, `INCOMPLETE` or `ERROR`.

After the first run has installed the scanner, consider disconnecting the network or running the audit in an isolated VM.

## Configuration

All settings live in the first code cell.

| Setting | Default | Purpose |
|---|---|---|
| `CACHE_ROOT` | `~/.cache/huggingface/hub` | Cache folder to audit. Change it if you use a custom `HF_HOME` or `HF_HUB_CACHE`. |
| `REPORT_ROOT` | `~/GGUF_Security_Reports` | Where reports are written. Must be outside the cache. |
| `SCANNER_ENV` | `~/.gguf-security-venv` | Dedicated virtual environment for GGUF Radar. Must be outside the cache. |
| `RADAR_VERSION` | `0.2.0` | Pinned GGUF Radar release. Read the release notes before changing it. |
| `INSTALL_MISSING` | `True` | Allow pip to install GGUF Radar (into `SCANNER_ENV`) and tqdm (into the notebook kernel) if missing. |
| `COMPUTE_SHA256` | `True` | Hash every scanned file. Also enables the integrity and duplicate checks. |
| `SCAN_TIMEOUT_SECONDS` | `None` | Per-file time limit. `None` means no limit. |
| `GGUF_WORKERS` | `1` | Models scanned in parallel. Keep 1 on hard disks; try 2-3 on NVMe. |
| `TEMPLATE_WORKERS` | `4` | Template files scanned in parallel. |
| `CHUNK_BYTES` | 8 MiB | Read size for hashing. |

## How it works

The notebook has five steps, each with its own progress bar.

1. **Configuration.** Validates the Python version and paths, and creates a timestamped report folder.
2. **Scanner setup.** Creates the scanner's virtual environment and installs the pinned GGUF Radar version if it is not already there. Your Unsloth environment is not touched.
3. **Discovery.** Walks the cache without following directory links or junctions, reads the first four bytes of each file to find GGUF data, and merges snapshot aliases that point to the same blob.
4. **Scan.** Runs GGUF Radar on each target in a separate process and hashes the file at the same time. Each result is appended to a journal as soon as it finishes.
5. **Reports.** Writes the JSON, CSV and HTML reports.

### Performance

- Hashing runs alongside the scan, so the two passes over each file overlap.
- Byte-identical copies of a model (same size and SHA-256) are scanned once; the others are marked `duplicate_of`. This matters on Windows caches without symlinks, where one model can be stored in several snapshots.
- The data progress bar advances as bytes are hashed, so it keeps moving inside multi-gigabyte files.

A full scan reads every byte of every model. Multi-terabyte caches can take hours.

### Isolation

- Scanner processes run in Python's isolated mode, with Hugging Face offline flags set and no inherited API token.
- All commands are run without a shell; file names and model strings never become commands.
- A separate process is **not** a sandbox, and offline flags are **not** a firewall. For untrusted files, use an isolated machine or VM.

## Output

Each run writes to `REPORT_ROOT/<run id>/`:

| File | Contents |
|---|---|
| `security_report.html` | Summary, per-file verdicts, hashes and scanner evidence. Findings are shown as escaped text. |
| `security_report.json` | Full results, including raw scanner findings. |
| `security_report.csv` | One row per target, safe to open in a spreadsheet. |
| `scan_journal.jsonl` | Results in completion order, written as the scan runs. Readable after an interrupted run. |
| `discovery.json` | Targets, discovery issues and files listed for separate review. |
| `template_NNNNN.json` | Raw GGUF Radar report for each template file. |

### Verdicts

| Verdict | Meaning |
|---|---|
| `CLEAN` | No recognized threat found in the inspected scope. |
| `SUSPICIOUS` | The scanner flagged something that needs review. |
| `MALICIOUS` | The scanner identified a known malicious pattern. |
| `INCOMPLETE` | Nothing flagged, but part of the file was not checked. |
| `ERROR` | The scan failed, the file changed during the scan, or a `.gguf` file has an invalid signature. |

### Overall status

The report shows `NO DETECTIONS IN COMPLETED SCOPE` only when all of these hold:

- at least one target was found
- every target was scanned and returned `CLEAN`
- discovery raised no issues
- no SHA-256 differs from its blob name

Otherwise the status is `REVIEW REQUIRED`.

## Limitations

- Static detection only. It cannot detect malicious behavior in otherwise valid weights.
- Coverage is limited to GGUF files and chat templates. Scripts, Safetensors content and pickle-based files need separate checks.
- GGUF Radar is itself a trusted dependency. It is pinned by version, not by file hash, and must be kept current.
- Hashes identify the scanned files. They do not prove publisher provenance without an independently trusted reference.
- The blob-name integrity check applies only to files stored as SHA-256-named blobs. Caches without symlinks show `n/a`.
- The notebook cannot verify your firewall, antivirus or installed Unsloth version.

## Optional: Microsoft Defender scan

GGUF Radar does not replace antivirus. To scan the cache with Defender, run this in a separate PowerShell window:

```powershell
Start-MpScan -ScanType CustomScan -ScanPath "$env:USERPROFILE\.cache\huggingface\hub"
```

Defender may quarantine files according to your security policy, which is why the notebook does not run it for you. Do not disable Defender or bypass its warnings.

## If a model is flagged

1. Do not load it.
2. Open the HTML report and read the scanner evidence for that file.
3. For a confirmed malicious model, stop using it and get a fresh copy from the original publisher.
4. If you have already run a command a suspicious model or template suggested, ask an IT or security administrator to check the machine.

## References

- [Malicious GGUF models on Hugging Face (Malspark research)](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- [GGUF Radar](https://github.com/Root0ne/gguf-radar)
- [GGUF Radar: Python API and exit codes](https://github.com/Root0ne/gguf-radar/blob/main/docs/ci-and-python.md)
- [GGUF Radar: local folders, templates and JSON output](https://github.com/Root0ne/gguf-radar/blob/main/docs/scanning.md)
- [Hugging Face cache layout](https://huggingface.co/docs/huggingface_hub/en/guides/manage-cache)
- [llama.cpp security policy](https://github.com/ggml-org/llama.cpp/blob/master/SECURITY.md)
