# LogLens

LogLens is a local, command-line Python script which counts records in a CSV log file sorted by log levels: INFO, WARN, or ERROR. It's built for undergraduate computing science students and new technical interns who understand basic CSV files and have used a terminal.

## Requirements to run LogLens

3 things are required to run LogLens:
1. a terminal that you can run commands
2. A CSV log file to analyze. An example file can be found here [Example log file] (data/sample_logs.csv)
3. Python 3.10 or newer is needed and only uses its standard library. You can check by running the command below in your terminal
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

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
