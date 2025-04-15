# 🔑 API Configuration Guide for WebHunter Elite Pro

## Table of Contents
- [Required APIs](#required-apis)
- [Configuration Methods](#configuration-methods)
- [API Setup Instructions](#api-setup-instructions)
- [Troubleshooting](#troubleshooting)

## Required APIs

| Service | Purpose | Free Tier Limits | Registration Link |
|---------|---------|------------------|-------------------|
| VirusTotal | Threat Intelligence | 500 req/day | [Register](https://www.virustotal.com/gui/join-us) |
| SecurityTrails | DNS Data | 50 req/month | [Register](https://securitytrails.com/app/signup) |
| Censys | Internet Intelligence | 250 req/month | [Register](https://censys.io/register) |
| Shodan | Network Security | 100 req/month | [Register](https://account.shodan.io/register) |

## Configuration Methods

### Method 1: Config File (Recommended)
Create `config.ini` in the root directory:

```ini
[API_KEYS]
virustotal = YOUR_VIRUSTOTAL_API_KEY
securitytrails = YOUR_SECURITYTRAILS_API_KEY
censys = YOUR_CENSYS_API_KEY
shodan = YOUR_SHODAN_API_KEY

[API_CONFIG]
rate_limit = true
timeout = 30
retry_count = 3