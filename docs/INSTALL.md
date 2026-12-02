# How to install LogLens and use it

This is the guide on how to install and get LogLens up and running. Please note that the example commands use `python` however some computers the Python launcher may be `python3` or `py` isntead.

## Requirements for Loglens

* Python 3.10 or newer. Check your version by running:
```bash
python --version
```
* A terminal to run commands
* A CSV file containing data logs with column headers of `timestamp`, `level`, and `message`. See here for an example: [Example log file](data/sample_logs.csv)

## Getting the program

1. Navigate to this repository's GitHub page. 
2. Look for the green button that says code and download the ZIP
3. Then extract it.
4. Make sure you are in the repository root in the terminal. It will have loglens.py, README.md, and both the data and docs folders.

Then move on to the Running a check section.

## Running a check

1. Navigate to the repository root in the terminal. It will have `loglens.py`, `README.md`, and both the `data` and `docs` folders.
2. Run LogLens on the sample file by running the command below:
```bash
python loglens.py --file data/sample_logs.csv
```
3. You should see:
```text
Records matching ALL: 6
```
4. You can also optionally add the --level flag with either `INFO`, `WARN`, and `ERROR` to count certain log levels such as the command below:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
5. You should see 
```text
Records matching ERROR: 2
```

Now move on to Using your own file section.

## Using your own file and usage

Take a look at the sample file for reference which can be found here: [Example log file](data/sample_logs.csv).

First, take a CSV file from your logging system and put it in the project directory. The CSV file needs the columns `timestamp`, `level`, and `message` or the tool might fail. Under the level column, it must have either `INFO`, `WARN`, or `ERROR`. To run it use the command below with the path to your CSV file after --file:
```bash
python loglens.py --file <pathtoyourlog.csv>
```

To see extra valid command line options:
```bash
python loglens.py --help
```

## Problems and fixes

- If you run into python isn't recognized, python launcher may be under a different name so try `python3` or `py` instead
- If you get a file not found error ensure you are in the root directory which will have `loglens.py`, `README.md`, and both the `data` and `docs` folders and ensure the `--file` argument is in your command
- If the program says there's a CSV error ensure the column headers are `timestamp`, `level`, and `message` and under the level column each row contains either `INFO`, `WARN`, or `ERROR` (uppercase).
- If there's a error about python syntax make sure you have python version 3.10 or higher and can check by running:
```bash
python --version
```
If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. If possible please describe step by step how you got to the error.
