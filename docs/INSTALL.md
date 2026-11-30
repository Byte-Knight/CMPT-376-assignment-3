# Set up and run LogLens

Set up LogLens from this repository, confirm it works with the sample CSV, and then count records in your own log. For an overview of the tool, see the [LogLens README](../README.md).

## Check Python

LogLens requires Python 3.10 or newer. It uses only the Python standard library.

In a terminal, check your Python version:

```bash
python --version
```

If your computer uses `python3` or `py` to launch Python, use that launcher for the version check and all commands below. If the version is older than 3.10, switch to a supported Python version before continuing.

## Download the repository files

1. Open the [repository home page](https://github.com/Byte-Knight/CMPT-376-assignment-3) on GitHub. Select **Code**, then **Download ZIP**.
2. Extract the ZIP and locate the folder containing `loglens.py` and the `data` folder. This folder is the repository root.
3. In your terminal, change to the repository root. Replace `path/to/extracted-folder` with the path to the folder you found in step 2. Keep the quotes if the path contains spaces.

   ```bash
   cd "path/to/extracted-folder"
   ```

Run the commands below from the repository root.

## Run the sample log

To count all records in the included [sample CSV log](../data/sample_logs.csv), omit the level filter:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To count only records at the `ERROR` level, add `--level ERROR`:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

## Use your own CSV

Your CSV must contain columns named exactly `timestamp`, `level`, and `message`. Replace `data/sample_logs.csv` in either example with the path to your CSV. Keep `--file` in the command. Put quotes around the path if it contains spaces.

For example, replace the quoted path below with the path to your CSV:

```bash
python loglens.py --file "path/to/your log.csv" --level ERROR
```

The optional `--level` flag accepts `INFO`, `WARN`, or `ERROR` in uppercase. Without the flag, LogLens counts all records. LogLens reads the CSV on your computer without uploading or modifying it.

To see the command-line options, run:

```bash
python loglens.py --help
```

## Troubleshoot a command

| Symptom | What to check |
| --- | --- |
| The terminal cannot find Python | Try `python3 --version` or `py --version`. Use a launcher that reports Python 3.10 or newer. |
| Python cannot open `loglens.py` | Change to the extracted folder that contains `loglens.py`. |
| LogLens reports `File not found` | Check the spelling and location of the path after `--file`. For the sample, use `data/sample_logs.csv` from the repository root. |
| LogLens cannot read the CSV | Check that your account has permission to read the file. |
| LogLens reports missing CSV columns | Check that the header row contains `timestamp`, `level`, and `message` with those exact spellings. |
| LogLens rejects the level | Use uppercase `INFO`, `WARN`, or `ERROR`. |

If you open a public issue, describe the problem and include a sanitized, minimal example when helpful. Keep private or sensitive log data out of the issue, including from any command or error message you share.

