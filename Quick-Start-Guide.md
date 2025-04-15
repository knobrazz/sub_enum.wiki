# 🚀 Subdomain Hunter - Quick Start Guide

## Command Line Options

| Option | Flag | Description | Default |
|--------|------|-------------|---------|
| Domain | `-d, --domain` | Single target domain | - |
| List | `-l, --list` | File containing multiple domains | - |
| Output | `-o, --output` | Output file name | subdomains.txt |
| Format | `-f, --format` | Output format (txt/json/md) | txt |
| Threads | `-t, --threads` | Number of concurrent threads | 5 |
| Validation | `--httpx` | Validate live subdomains | False |

## Basic Usage

### Single Domain Scan
```powershell
# Basic scan
python sub_enum.py -d example.com

# With custom output file
python sub_enum.py -d example.com -o results.txt

# With JSON format
python sub_enum.py -d example.com -f json -o results.json