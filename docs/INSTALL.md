Run LogLens for the first time

Check Python

You need Python 3.10 or newer. No extra packages are needed. Open a terminal and check your version:

python --version

If your computer uses python3 or py, use that name instead of python in each command. If your version is older than 3.10, update Python before continuing.

Get the project files

On the GitHub repository page, select Code, then Download ZIP. Extract the ZIP. Inside the extracted files, find the folder that contains both loglens.py and the data folder. Open a terminal in that folder.

Run the sample

Count all rows in the sample log:

python loglens.py --file data/sample_logs.csv

Expected output:

Records matching ALL: 6

The sample has six records. To count only errors or use your own CSV, follow the examples in README.md.

If a command fails

If Python cannot open loglens.py, check that your terminal is in the folder containing that file.

If LogLens says File not found, check the path after --file. The sample file is named sample_logs.csv and is inside the data folder.

If LogLens reports missing columns, check the first row of your CSV. It must include timestamp, level, and message, spelled in lowercase.

If LogLens rejects a level, use INFO, WARN, or ERROR in uppercase.

When asking for help in a public issue, include the error message and say whether it happens with the sample. Keep private logs off the issue. If someone needs an example, share a few rows with made-up values.
