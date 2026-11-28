# LogLens

LogLens is a local Python command-line tool that counts records in a CSV log. This guide is for computing students and new technical interns who are familiar with CSV files and the terminal and are using LogLens for the first time.

Use the tool to count all records or count records with a specific log level. LogLens leaves the input file unchanged and processes it on your computer without uploading it. The result is a record count. Diagnosing the cause of an error requires reviewing the log separately.

## Requirements

- Python 3.10 or newer
- The LogLens repository files

LogLens uses the Python standard library, so no additional packages are required.

## Quick start

Follow the [installation and usage guide](docs/INSTALL.md) to download and extract the files. In your terminal, open the repository root, the folder containing `loglens.py`. Run this command to count the `ERROR` records in the included sample log:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

If your Python launcher is `python3` or `py`, use it in place of `python`.

## Use your own CSV

Your CSV must contain columns named `timestamp`, `level`, and `message`. See the [sample CSV log](data/sample_logs.csv) for an example.

Pass the path to your CSV with `--file`. To count records at one level, add `--level` followed by `INFO`, `WARN`, or `ERROR`. Omit `--level` to count all records.

## Get help

See the [troubleshooting steps](docs/INSTALL.md#troubleshoot-a-command) if a command fails. If you report a problem in a public issue, describe what happened and include a sanitized, minimal example when helpful. Keep private or sensitive log data out of public issues.
