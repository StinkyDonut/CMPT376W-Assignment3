# LogLens

LogLens counts rows in a CSV log file. It reads the file on your computer, leaves it unchanged, and prints a count in the terminal.

For your first run, [set up LogLens and check the sample](docs/INSTALL.md).

## Count errors in the sample

From the folder that contains `loglens.py`, run this command:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Two rows are marked `ERROR`. To see what was recorded in each case, read those rows in the [sample log](data/sample_logs.csv).

## Use your own CSV file

1. Check that the first row includes the headers `timestamp`, `level`, and `message`.
2. In the command above, replace `data/sample_logs.csv` with the path to your file. Put the path in double quotes if it contains spaces.
3. Choose what to count. Use `--level INFO`, `--level WARN`, or `--level ERROR` for one level. Leave out `--level` and its value to count all rows.
