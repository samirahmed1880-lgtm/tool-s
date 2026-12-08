# tool-s
use responsibility 
# tool-s

> A network and recon toolkit for Termux with a themed terminal UI.
> Open it with one short command: `ts`

```
  _____ ___   ___  _          ____
 |_   _/ _ \ / _ \| |        / ___|
   | || | | | | | | |  ____  \___ \
   | || |_| | |_| | |_|____|  ___) |
   |_| \___/ \___/|____|     |____/
```

![Platform](https://img.shields.io/badge/platform-Termux-brightgreen)
![Shell](https://img.shields.io/badge/shell-bash-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Install (copy and paste)

```bash
pkg install git -y
git clone https://github.com/YOUR_USERNAME/tool-s.git
cd tool-s
bash install.sh
```

Or as one line:

```bash
pkg install git -y && git clone https://github.com/YOUR_USERNAME/tool-s.git && cd tool-s && bash install.sh
```

## Open it

```bash
ts
```

`tool-s` works too.

## Features

| # | Tool | What it does |
|---|------|--------------|
| 1 | Nmap Scanner | Quick, service, all-port, aggressive or custom scans |
| 2 | IP Tracer | Location, ISP and timezone for an IP or domain |
| 3 | Whois Lookup | Domain and IP registration info |
| 4 | DNS Lookup | A, AAAA, MX, NS and TXT records |
| 5 | Ping & Traceroute | Reachability and route to a host |
| 6 | HTTP Headers | Response headers of a website |
| 7 | SSL Certificate | Subject, issuer and expiry dates |
| 8 | My Network | Your public and local IP |
| 9 | Quick Recon Report | IP, whois, DNS, headers and SSL in one report |
| 10 | RED HAWK | Website recon framework (auto-installed) |
| 11 | View Logs | Every scan is saved automatically |

Extras: 5 color themes, online/offline status bar, `✔` markers for installed tools, in-app updater, and results saved to `~/tool-s-logs`.

## Quick commands

Skip the menu and run a tool directly:

```bash
ts scan example.com      # quick nmap scan
ts ip 8.8.8.8            # IP lookup
ts whois example.com     # whois
ts dns example.com       # DNS records
ts headers example.com   # HTTP headers
ts ssl example.com       # SSL certificate
ts recon example.com     # full report
ts -h                    # help
```

## Menu keys

| Key | Action |
|-----|--------|
| `1`-`11` | Run a tool |
| `t` | Change theme |
| `u` | Update |
| `h` | Help |
| `x` | Exit the tool (stays in Termux) |

## Update

```bash
cd tool-s
git pull
bash install.sh
```

Or press `u` inside the tool.

## Uninstall

```bash
cd tool-s
bash uninstall.sh
```

## Troubleshooting

```bash
# "bad interpreter" or strange errors (Windows line endings)
sed -i 's/\r$//' tool-s.sh install.sh

# "command not found: ts"
bash install.sh
```

## Disclaimer

This project is for **education and authorized security testing only**.
Only scan systems you own or have written permission to test.
The author is not responsible for misuse.

## License

MIT
