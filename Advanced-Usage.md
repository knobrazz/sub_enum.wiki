# Advanced Usage Guide

## Command-Line Arguments
| Argument | Description | Example |
|----------|-------------|---------|
| `-d, --domain` | Target domain | `-d example.com` |
| `-l, --list` | Domain list file | `-l domains.txt` |
| `-o, --output` | Output file name | `-o results.txt` |
| `-f, --format` | Output format (txt/json/md) | `-f json` |
| `-t, --threads` | Thread count (1-50) | `-t 10` |
| `--httpx` | Validate live subdomains | `--httpx` |
| `--silent` | Suppress output | `--silent` |
| `--timeout` | Request timeout (seconds) | `--timeout 30` |

## Advanced Scanning Techniques

### Performance Optimization
```powershell
# High-Performance Scan
python sub_enum.py -d example.com -t 30 --timeout 10

# Stealth Scan
python sub_enum.py -d example.com -t 5 --timeout 60