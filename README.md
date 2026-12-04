# python-security-tools

A collection of 11 Python scripts created, adapted, and tested during cybersecurity lab sessions and study exercises across network scanning, MITM/spoofing, traffic inspection, web checks, and OSINT.

---

## Overview

These scripts were built and run in isolated lab environments to practice how network protocols behave, how packets and traffic can be inspected or modified, how basic web security checks work, and how CLI reconnaissance scripts operate.

---

## Scripts & Modules

### Network & MITM / Spoofing
- **`net_scan.py`**     -      Discovers active hosts and MAC addresses on a local network using ARP.
- **`ARP_spoof.py`** —          Sends ARP replies to test ARP cache poisoning in a lab network.
- **`detector_arp_spoof.py`** — Monitors ARP traffic for signs of spoofing or MAC mismatches.
- **`dns_spoof.py`**     -      Intercepts queued packets and crafts spoofed DNS responses in lab tests.
- **`replace_donwload.py`**  —   Intercepts HTTP download responses in transit during controlled lab tests.

### Traffic & IP Utilities
- **`packet_sniffer.py`** — Captures and inspects network packets and HTTP traffic.
- **`ipfuscator.py`**     — Converts IPv4 addresses into alternative representations (hex, octal, decimal, etc.).

### Web & OSINT
- **`scanner.py`**        —        Crawls pages, links, and forms on lab targets.
- **`vulnerability_scanner.py`** — Runs basic automated checks (such as form/XSS tests) on test targets.
- **`blackbird.py`**      —      CLI utility for checking username/account presence across platforms.
- **`script.py`** — Helper/testing script from practical exercises.

---

## Installation

1. Clone the repository:

```bash
git clone [https://github.com/columna0/python-security-tools.git](https://github.com/columna0/python-security-tools.git)
cd python-security-tools
```

2. Install Python dependencies:

```bash
pip install -r requirements.txt
```

3. Ensure system-level dependencies are present where needed (Python 3, Linux for raw socket / `scapy` / `netfilterqueue` workflows, and `iptables` NFQUEUE rules where applicable).

---

## Usage

Check command-line options or arguments for a script before running:

```bash
sudo python3 net_scan.py --help
```

Example lab commands:

```bash
# Discover hosts on a local network
sudo python3 net_scan.py -t <target-subnet>

# Monitor ARP traffic during lab testing
sudo python3 detector_arp_spoof.py -i <interface>
```

---

## Notes & Scope

- Several scripts were adapted or expanded during coursework and lab practice rather than built as standalone production frameworks.
- Packet-level and spoofing scripts assume a controlled local lab environment and appropriate permissions.

---

## Disclaimer

For educational and authorized lab/testing use only. Do not run these scripts against systems, networks, or targets without explicit permission.
