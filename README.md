# LogLens

LogLens (`v1.0`) is a local command line Python tool for parsing system log files.
 
## Requirements

* **Python 3.10 or newer**
* **Valid CSV log file** with column headers `timestamp`, `level`, and `message`. See `data/sample_logs.csv` for an example.

## Getting Started

For installation, beginning steps, and troubleshooting, see [LogLens Installation and Usage Guide](docs/INSTALL.md).

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Questions

Email the loglens.support@example.com for general support. See [LogLens Installation and Usage Guide](docs/INSTALL.md) for bug reporting.
