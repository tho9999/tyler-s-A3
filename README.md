# LogLens

LogLens is a local, command-line Python script which counts records in a CSV log file sorted by log levels: `INFO`, `WARN`, and `ERROR`. It's built for undergraduate computing science students and new technical interns who understand basic CSV files and have used a terminal. Below is the walkthrough of the basics of LogLens. The example commands use `python` however some computers the Python launcher may be `python3` or `py` isntead.

## Requirements to run LogLens

3 things are required to run LogLens:
1. a terminal that you can run commands
2. A CSV log file to analyze. An example file can be found here [Example log file](data/sample_logs.csv)
3. Python **3.10** or newer is needed and only uses its standard library. You can check by running the command below in your terminal
```bash
python --version
```

## Quick start

1. Get the required files. In the repository's GitHub page click the button that says Code, then click download zip and extract the file.
2. Open the terminal in the repository root, it should have loglens.py. All commands should be run from this location.
3. Run LogLens using the sample data with the following command:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
It should give the following result:
```text
Records matching ERROR: 2
```

## Using the program

The --file along with the path to file is required. The --level is not required and will count only the given level of what you input of either `INFO`, `WARN`, and `ERROR`. If the --level flag is left out the program will count all records. Run the following command once your in the root:
```bash
python loglens.py --file <path to csv> [--level <LEVEL>]
```
To see valid command line options run:
```bash
python loglens.py --help
```

## Input format

The program takes only CSV files and expects column headers named excactly `timestamp`, `level`, and `message`. Each row's level should be `INFO`, `WARN`, and `ERROR` (uppercase). An example file on how the csv should look can be found here [Example log file](data/sample_logs.csv).

## Troubleshooting

If there's any issues please first consult the installation guide first which can be located here: [Installation guide](docs/INSTALL.md). This program does **not** diagnose system failures, repair/modify the input CSV, or does anything outside of the user's computer. If there's still issues you can open a issue in this repository describing the issue and how it occurs.
