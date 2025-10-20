# Task 1 — Local Network Port Scanning

## Objective
Discover devices and open ports on my local network to understand service exposure and risks.

## Detected Subnet
- **Subnet tested:** 192.168.0.0/24

## Hosts discovered (ping sweep)
- 192.168.0.1
- 192.168.0.153
- 192.168.0.176
- 192.168.0.181
- 192.168.0.187
- 192.168.0.156 (Kali machine)

## Tools used
- Nmap
- Tshark/Wireshark (optional)

## How to reproduce (example commands)
```
sudo nmap -sn 192.168.0.0/24 -oN Task1-ScanResults/discovery_hosts.txt
sudo nmap -sS 192.168.0.1 192.168.0.153 192.168.0.176 192.168.0.181 192.168.0.187 192.168.0.156 -oN Task1-ScanResults/scan_common.txt -oX Task1-ScanResults/scan_common.xml
sudo nmap -sS -p- -T4 192.168.0.153 -oN Task1-ScanResults/scan_allports_192.168.0.153.txt -oX Task1-ScanResults/scan_allports_192.168.0.153.xml
sudo nmap -sS -sV -sC -p <ports> 192.168.0.153 -oN Task1-ScanResults/scan_sV_192.168.0.153.txt -oX Task1-ScanResults/scan_sV_192.168.0.153.xml
```
## Included files
- `Task1-ScanResults/` — Nmap outputs and optional pcap.
- `docs/screenshots/` — screenshots of terminal/Wireshark.
- `risk_analysis.md` — remediation suggestions for open services.

## Notes
Replace placeholders and `<ports>` with actual values from your scans. Update risk_analysis.md with concrete remediation steps per finding.
