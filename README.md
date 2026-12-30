# Python Security Tools

A collection of Python scripts written during a cybersecurity course, covering network-layer attacks and defenses, traffic analysis, and web application vulnerability scanning.

## Overview

This repository documents hands-on learning in network security (ARP/DNS spoofing and detection, MITM traffic manipulation), packet analysis, and web application security (XSS scanning). Scripts were built progressively through guided lab exercises; some reflect course-provided structures adapted and extended with original logic.

## ⚠️ Scope & Disclaimer

All networking and MITM scripts here were written for isolated lab environments as part of coursework. They are intended for educational use only, on networks and systems you own or have explicit authorization to test. Running these against systems you don't control is illegal in most jurisdictions.

## Repository Contents

### Network Security

| File | Description |
|------|-------------|
| `net_scan.py` | ARP-based local network discovery — identifies live hosts and their MAC addresses. |
| `ARP_spoof.py` | ARP spoofing exercise — demonstrates MITM positioning between a target and gateway. |
| `detector_arp_spoof.py` | Detects ARP spoofing by cross-checking claimed vs. actual MAC addresses for a given IP. |
| `dns_spoof.py` | DNS response spoofing via NetfilterQueue — redirects resolution for a targeted domain. |
| `replace_download.py` | In-flight HTTP file-response replacement over an intercepted connection. |

### Traffic Analysis

| File | Description |
|------|-------------|
| `packet_sniffer.py` | Captures HTTP traffic and inspects raw payloads for credential data sent in cleartext. |

### Web Application Security

| File | Description |
|------|-------------|
| `scanner.py` | Crawls a target site, extracts forms/links, and tests for reflected XSS vulnerabilities. |
| `vulnerability_scanner.py` | Configures and runs `scanner.py` against a target, including authenticated session handling. |

## Requirements

See `requirements.txt`. Core dependencies include `scapy` and `netfilterqueue` for packet-level scripts, and `requests` / `beautifulsoup4` for the web scanner.

## Notes

- These scripts were developed as part of a structured learning path and reflect incremental understanding at the time of writing — some are intentionally simple or unoptimized.
- Not all scripts have been exhaustively tested outside lab conditions.

## License

Educational use only — see disclaimer above.
