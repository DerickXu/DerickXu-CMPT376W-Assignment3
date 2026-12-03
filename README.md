# LogLens

LogLens (`v1.0`) is a local command line Python tool for parsing system log files.
 
## Requirements

* **Python 3.10 or newer**
* **Valid CSV log file** with column headers `timestamp`, `level`, and `message`. See `data/sample_logs.csv` for an example.

## Getting Started

For installation, beginning steps, and troubleshooting, see [LogLens Installation and Usage GUide](docs/INSTALL.md).

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
