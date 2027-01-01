 HawkEye Lab Investigation

 Project Overview

This project documents the investigation of the HawkEye Blue Team CTF challenge from CyberDefenders.

The main objective is to analyse suspicious network traffic, identify malware activity, investigate possible data exfiltration, and document Indicators of Compromise (IOCs).

 Lab Platform
[CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges)

Lab Name:HawkEye

 Objectives
- Analyse network traffic using Wireshark.
- Identify the infected host.
- Investigate suspicious executable downloads.
- Calculate and verify the malware SHA-256 hash.
- Analyse suspicious SMTP communication.
- Identify Indicators of Compromise (IOCs).
- Map attack techniques to MITRE ATT&CK.
- Recommend incident response actions.

Tools Used

| Tool       | Purpose                   |
| ---------- | ------------------------- |
| Wireshark  | Network traffic analysis  |
| TShark     | Packet extraction         |
| PowerShell | File hashing              |
| VirusTotal | Malware hash verification |
| CyberChef  | Base64 decoding           |

 Investigation Findings

- Victim Host: BEIJING-5CD1-PC
- Internal IP: 10.4.10.132
- Malicious Domain: proforma-invoices.com
- Downloaded File: tkraw_Protected99.exe
- VirusTotal Detection:57/69
- SMTP Server IP: 23.229.162.69
- Severity:High

Indicators of Compromise (IOCs)

- Domain: proforma-invoices.com
- IP: 217.182.138.150
- File: tkraw_Protected99.exe
- SHA-256: 62099532750dad1054b127689680c38590033fa0bdfa4fb40c7b4dcb2607fb11
- Domain: macwinlogistics.in

 Repository Structure

- `Report/` – Final investigation report.
- `Screenshots/Wireshark/` – Network analysis screenshots.
- `Screenshots/VirusTotal/` – Malware verification screenshots.
- `Screenshots/CyberChef/` – Decoding screenshots.
- `Evidence/` – Investigation notes.

Investigation Status

Network findings and malware hash have been verified. SMTP message body decoding is pending to confirm the stolen information.

Conclusion
This investigation demonstrates the use of network forensic tools to identify suspicious executable downloads, investigate outbound SMTP traffic, and document potential malware-related activity.



**Note:** This is a cybersecurity lab investigation and not a real-world incident response engagement.
