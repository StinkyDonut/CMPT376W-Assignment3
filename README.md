LogLens

LogLens counts rows in a CSV log file and prints the count in your terminal. It reads the file on your computer and leaves it unchanged.

For your first run, follow the steps in docs/INSTALL.md. The project includes a sample log you can use.

Count errors in the sample

Open a terminal in the folder that contains loglens.py. Run this command:

python loglens.py --file data/sample_logs.csv --level ERROR

Expected output:

Records matching ERROR: 2

Two rows in the sample have the level ERROR. To see what happened in each case, read the message in that row.

Use your own CSV file

Your CSV must have three headers named timestamp, level, and message. Replace data/sample_logs.csv in the command with the path to your file. Put the path in double quotes if it contains spaces.

Use INFO, WARN, or ERROR after --level to count rows with that level. Use uppercase letters. To count every row, leave out --level and its value.
