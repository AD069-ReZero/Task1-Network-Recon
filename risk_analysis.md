## Risk Analysis
IP: 192.168.0.1
Port: 22
Service: OpenSSH 7.9p1
Risk: Remote admin access — risk of brute-force and credential compromise.
Remediation: Disable password authentication, enable key-based auth, restrict source IP via firewall, ensure OpenSSH is patched.
Priority: High
Notes: See Task1-ScanResults/scan_sV_192.168.0.1.txt for version info.
