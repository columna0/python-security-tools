# python-security-tools

A student cybersecurity portfolio repository of 11 Python scripts collected, adapted, and documented during coursework and lab exercises (including guided sessions at U-Study IT Academy). Built as an honest record of hands-on learning for a Türkiye Bursları application rather than a production security suite.

## Project Overview

This repository brings together study scripts across ARP discovery, spoofing/detection pairs, packet inspection, web crawling/scanning, IP representation utilities, OSINT CLI tooling, and exploit-research study. Several files are work-in-progress or tutorial-derived scripts containing syntax, logic, or environment-specific bugs, and **not all files have been verified as tested end-to-end**.

### Scripts Snapshot

* **`net_scan.py`** — Scapy ARP host/MAC scanner hardcoding `192.168.1.1/24`.
* **`ARP_spoof.py`** — Scapy bidirectional ARP cache-poisoning script hardcoding `172.20.10.2` and `172.20.10.1`, with restore logic on `KeyboardInterrupt`.
* **`detector_arp_spoof.py`** — Scapy ARP-reply monitor hardcoding `wlan0` that flags MAC mismatches via `get_mac()`.
* **`dns_spoof.py`** — `NetfilterQueue` + Scapy DNS response spoofer hardcoding `www.freeversions.ru.` and `8.8.8.8` (note: `packet.accept()` sits inside the `if` block, so non-matching packets are not explicitly accepted there).
* **`replace_download.py`** — `NetfilterQueue` HTTP `.rar` response-replacement draft; contains bugs/placeholders (`scapy.TSP` typo, `Loaction` header typo, unused `set_load` text argument, and a hardcoded external redirect URL).
* **`packet_sniffer.py`** — Scapy HTTP request and raw-payload sniffer hardcoding `wlan0`.
* **`ipfuscator.py`** — IPv4 decimal, hex, octal, and padded/randomized formatting CLI carrying upstream attribution.
* **`scanner.py`** — Link/form crawler and reflected-XSS check class; contains syntax and runtime defects (`request` import typo, `pattern:` syntax, `parsed html`, variable ordering in `run_scanner`, and `crawl` recursion gated inside `#` check).
* **`vulnerability_scanner.py`** — Runner script importing `scanner`; contains placeholder/typo target (`exapmle.com`) and sample credentials.
* **`blackbird.py`** — Upstream CLI OSINT entry script with minor argument/guard edits and Russian comments; core submodules (`src/config.py`, `modules/*`) are not included in this snapshot.
* **`lab_helper.py`** — CLI script containing a CVE-2024-34102 (Magento/Adobe Commerce XML entity injection) PoC structure with embedded banner credit; contains syntax defects (`parse_args()` line join, `if name == "main":`).

## My Contribution

* **Organized & labeled lab artifacts:** Grouped all 11 scripts into a single portfolio repository with instructor guidance during training, distinguishing adapted lab scripts from third-party utilities.
* **Tracked edits & caveats:** Documented small adjustments (such as `blackbird.py` argument/guard notes and file renames like `lab_helper.py`) while explicitly calling out unverified modules and code defects.
* **Prioritized engineering honesty:** Kept limitations, hardcoded targets, and upstream origins visible so reviewers can evaluate real fundamentals rather than inflated claims.

## Learning Outcomes

* **Network & traffic mechanics:** Practical reading of ARP requests/replies, MAC restoration, `wlan0` sniffing, and `iptables`/NFQUEUE interception trade-offs.
* **Attack vs. detection comparison:** Pairing `ARP_spoof.py` with `detector_arp_spoof.py` clarified how naive active `get_mac()` checks behave under spoofed traffic.
* **Debugging & review discipline:** Inspecting `scanner.py`, `replace_download.py`, `dns_spoof.py`, and `lab_helper.py` reinforced why syntax verification, authorization, and isolated environments matter before running anything.

## Credits & Attribution

* **Instructor & lab guidance:** Coursework framing and guided exercises at U-Study IT Academy (exact instructor/cohort details to be confirmed).
* **Upstream & embedded attributions:**
  * `ipfuscator.py` — Credits Vincent Yiu (`@vysecurity`, `https://www.github.com/vysec/IPFuscator`).
  * `lab_helper.py` — Embedded banner credits `x.com / mohamednab1l` for a CVE-2024-34102 PoC layout.
  * `blackbird.py` — Upstream OSINT CLI project (exact upstream URL, license, and missing `src/` tree to be confirmed).
* **Ecosystem libraries:** Python standard library plus third-party packages such as `scapy`, `netfilterqueue`, `requests`, `BeautifulSoup`, and `rich`.

## Scope & Disclaimer

For educational analysis and authorized, isolated lab environments only. Do not execute network-manipulation, spoofing, or exploit scripts against systems, networks, or targets without explicit permission.
