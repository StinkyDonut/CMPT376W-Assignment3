# Run LogLens for the first time

LogLens requires Python 3.10 or newer and uses only the Python standard library.

## Check Python

Open a terminal and check your Python version:

```bash
python --version
```

If your computer uses `python3` or `py`, use that name in place of `python` in each command. If the version is older than 3.10, install Python 3.10 or newer before continuing.

## Download the files and run the sample

1. On the repository page, select **Code**, then **Download ZIP**.
2. Extract the ZIP. Find the folder that contains both `loglens.py` and the `data` folder, and open a terminal there.
3. Run the sample command below. It counts all rows in the included log.

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

If you see six, the sample ran as expected. Next, [count only errors or use your own CSV file](../README.md#count-errors-in-the-sample).

## If a command fails

- **Python cannot open `loglens.py`.** Check that the terminal is open in the folder containing the script.
- **LogLens reports `File not found`.** Check the path after `--file`. For the sample, use `data/sample_logs.csv`.
- **LogLens reports missing columns.** Check the first row of your CSV for `timestamp`, `level`, and `message`. Use these exact names.
- **LogLens rejects a level.** Use `INFO`, `WARN`, or `ERROR` in uppercase.

When asking for help in a public issue, give the error message and say whether it also occurs with the sample. Remove private names or paths from the message. Keep your log private and use made-up values if a few rows are needed.
