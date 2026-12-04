# LogLens

LogLens (`v1.0`) is a local command line Python tool for parsing system log files. It counts records by log level, and it will not diagnose or fix system failures.
 
## Requirements

* **Python 3.10 or newer**
* **Valid CSV log file** with column headers `timestamp`, `level`, and `message`. See `data/sample_logs.csv` for an example.

## Getting Started

For installation, beginning steps, and troubleshooting, see [LogLens Installation and Usage Guide](docs/INSTALL.md).

## Quick Start

LogLens (`v1.0`) is a standalone Python tool. Pass the CSV log file and optionally the severity level.
See the [Fact Sheet](docs/FACT_SHEET.md) for all possible flags and usages.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

## Questions

See [Problem and Bug Reporting](docs/INSTALL.md#Problem-and-Bug-Reporting).
