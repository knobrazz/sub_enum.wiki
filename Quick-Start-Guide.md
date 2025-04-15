# 🚀 Quick Start Guide - Subdomain Hunter

## Table of Contents
- [Command Line Options](#command-line-options)
- [Basic Usage](#basic-usage)
- [Advanced Usage](#advanced-usage)
- [Output Options](#output-options)
- [Examples](#examples)

## Command Line Options

| Option | Flag | Description | Example |
|--------|------|-------------|---------|
| Domain | `-d, --domain` | Single target domain | `-d example.com` |
| List | `-l, --list` | File containing domains | `-l domains.txt` |
| Output | `-o, --output` | Output file name | `-o results.txt` |
| Format | `-f, --format` | Output format (txt/json/md) | `-f json` |
| Threads | `-t, --threads` | Number of threads (1-50) | `-t 10` |
| Validation | `--httpx` | Validate live subdomains | `--httpx` |
| Silent Mode | `--silent` | Suppress terminal output | `--silent` |
| Debug | `--debug` | Enable debug logging | `--debug` |
| API Check | `--verify-apis` | Verify API configurations | `--verify-apis` |
| Rate Limit | `--rate-limit` | Enable rate limiting | `--rate-limit` |
| Timeout | `--timeout` | Request timeout in seconds | `--timeout 30` |
| Batch Size | `--batch-size` | Subdomain batch size | `--batch-size 100` |
| Memory Efficient | `--memory-efficient` | Reduce memory usage | `--memory-efficient` |
| Version | `--version` | Show version info | `--version` |
| Help | `-h, --help` | Show help message | `--help` |

## Basic Usage

### Single Domain Scans
```powershell
# Basic scan
python sub_enum.py -d example.com

# With output file
python sub_enum.py -d example.com -o results.txt

# With specific format
python sub_enum.py -d example.com -f json -o scan.json