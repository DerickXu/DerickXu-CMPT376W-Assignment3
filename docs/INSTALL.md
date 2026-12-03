# LogLens Installation and Usage Guide

An installation and usage guide for **LogLens** (`v1.0`). Technical experience with command line interfaces and CSV log files is recommended.

## Requirements

* **Python 3.10 or newer**
* **Valid CSV log file** with column headers `timestamp`, `level`, and `message`. See `data/sample_logs.csv` for an example.

## Step (1) Obtain the Repository

Select the green **Code** button and then select **Download ZIP**. Wait until the download is complete. Extract the downloaded ZIP archive.

## Step (2) Navigate to LogLens Repository

Open the command line interface.
* Terminal for MacOS/Linux
* Command Prompt/PowerShell for Windows 10 or later

Navigate to the root of the extracted folder.

```bash
cd path/to/extracted/loglens
```
## Step (3) Run LogLens

### Demonstration with provided sample CSV file `data/sample_logs.csv`.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
output:

```text
Records matching ERROR: 2
```

### Pass the relative or absolute file path to your CSV log file.

```bash
python python loglens.py --file path/to/logs.csv --level ERROR
```
## Problem and Bug Reporting

Open a GitHub issue if you encounter a bug or problem. **DO NOT** upload raw CSV file logs. Please provide a minimal, redacted/sanitized CSV file to demonstrate the issue, if necessary. 
