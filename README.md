# python-security-tools

A student cybersecurity portfolio repository bringing together 11 Python scripts collected, adapted, and documented during coursework and lab exercises with guidance from U-Study IT Academy.

## Overview

This repository organizes study scripts across network discovery, ARP/DNS spoofing and detection exercises, packet inspection, web crawling and scanning, IP representation utilities, OSINT CLI tooling, and vulnerability research study. Files vary in completeness and verification status, reflecting coursework artifacts and drafts rather than a production security suite.

### Scripts

* **`net_scan.py`** — Scapy-based ARP host and MAC discovery script (coursework/lab adaptation; runtime verification not recorded).
* **`ARP_spoof.py`** — Scapy ARP cache-poisoning script with restore logic on interrupt (coursework/lab adaptation; runtime verification not recorded).
* **`detector_arp_spoof.py`** — Scapy ARP-reply monitor comparing observed MAC addresses against lookup results (coursework/lab adaptation; runtime verification not recorded).
* **`dns_spoof.py`** — `NetfilterQueue` and Scapy DNS response script (coursework/lab adaptation; runtime verification not recorded).
* **`replace_download.py`** — `NetfilterQueue` HTTP response-replacement draft (coursework/lab adaptation; runtime verification not recorded).
* **`packet_sniffer.py`** — Scapy HTTP request and payload inspection script (coursework/lab adaptation; runtime verification not recorded).
* **`ipfuscator.py`** — IPv4 format and representation utility (attributed to upstream author Vincent Yiu / `@vysecurity`; local modification status not separately verified).
* **`scanner.py`** — Link/form crawler and basic reflected-XSS check class (coursework/lab adaptation; runtime verification not recorded).
* **`vulnerability_scanner.py`** — Runner script invoking `scanner.py` with placeholder target configuration (coursework/lab adaptation; runtime verification not recorded).
* **`blackbird.py`** — CLI OSINT entry script (upstream project adaptation with minor argument/guard edits; full repository submodules and upstream license details not included here).
* **`lab_helper.py`** — CLI script containing a CVE-2024-34102 proof-of-concept layout with an embedded banner credit (adapted/renamed study file; runtime verification not recorded).

## Contributions

* Grouped and named all 11 scripts into a single portfolio structure under instructor guidance during U-Study IT Academy exercises.
* Separated adapted lab scripts from upstream utilities and embedded proof-of-concept material where authorship is external.
* Preserved placeholder targets, interface defaults, and draft notes rather than obscuring incomplete work.

## Learning Outcomes

* Examined Layer 2/3 protocol behavior across ARP discovery, spoofing/detection pairing, packet sniffing, and `NetfilterQueue` interception.
* Studied how web crawlers, form handlers, and CLI argument parsers are structured in Python.
* Practiced source attribution and scope boundaries when organizing third-party reference code alongside study scripts.

## Credits

* **Instructor guidance:** U-Study IT Academy coursework and lab framing (specific instructor and cohort metadata not listed).
* **Upstream & embedded attributions:**
  * `ipfuscator.py` — Vincent Yiu (`@vysecurity`, `https://github.com/vysec/IPFuscator`).
  * `lab_helper.py` — Banner attribution to `x.com / mohamednab1l` for a CVE-2024-34102 PoC layout.
  * `blackbird.py` — Upstream OSINT CLI project (exact upstream reference and accompanying `src/` modules to be linked by the maintainer).
* **Libraries:** Python standard library and third-party packages referenced in the scripts (such as `scapy`, `netfilterqueue`, `requests`, `BeautifulSoup`, and `rich`).

## Scope

For educational study and authorized, isolated lab environments only. Do not run network-manipulation, spoofing, or exploit scripts against systems, networks, or targets without explicit permission.
