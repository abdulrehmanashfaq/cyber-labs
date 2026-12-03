# Cyber Labs

Write-ups of the hands-on SOC, threat hunting and DFIR labs I have completed. Each folder holds one lab: the scenario, the investigation steps, the queries and commands I used, and screenshots of the evidence.

> Companion repo: my study notes live in [SOC-Analyst-Notes](https://github.com/abdulrehmanashfaq/SOC-Analyst-Notes).
>
> These write-ups are for learning and defensive use only. Do not visit or interact with any URLs, domains or IPs shown in the labs — they are indicators from real or simulated attacks.

## Skills Covered

| Area | Tools and techniques |
| --- | --- |
| SIEM investigation | Splunk (SPL), ELK / Kibana, log parsing and field extraction |
| Network forensics | Wireshark, TShark, Zeek, Snort, Suricata, Brim/Zui |
| Endpoint forensics | Windows Event Logs, Sysmon, PowerShell logs, memory and disk artefacts |
| Threat intelligence | VirusTotal and TI lookups, IOC extraction (IPs, hashes, domains, URLs) |
| Detection engineering | Sigma rules, Sysmon-based detections |
| Incident response | Phishing analysis, ransomware cases, web server compromise, timelines and MITRE ATT&CK mapping |

## Labs

### Threat Actor and Full Intrusion Investigations

| Lab | Focus | Main tools |
| --- | --- | --- |
| [Boogeyman 1](Boogeyman%201/) | Phishing to objective: analyse a threat group's TTPs from initial access onwards | Email analysis, Windows logs, Wireshark |
| [Boogeyman 2](Boogeyman%202/) | The Boogeyman returns with new TTPs after improved defences | Phishing analysis, Volatility (memory forensics) |
| [Boogeyman 3](Boogeyman%203/) | The Boogeyman targets an MSSP-monitored network | ELK / Kibana, Sysmon |
| [Tempest](Tempest/) | Reconstruct an incident on a compromised host from endpoint and network artefacts | Windows Event Logs, Sysmon, Wireshark, Brim |
| [Slingshot](Slingshot/) | Retrace a web server enumeration, exploitation and data theft | Web logs, timeline building |
| [The Silent Transfer](The%20Silent%20Transfer/) | Threat hunt across IDS and network logs for a quiet data transfer | Snort, Zeek, Wireshark, TShark |

### Splunk Investigations

| Lab | Focus |
| --- | --- |
| [Splunk: Setting Up SOC Lab](Splunk%3ASetting%20Up%20SOC%20LAB/) | Install and configure Splunk on Linux, add log sources and forward data |
| [Investigate with Splunk](Investigate%20with%20Splunk/) | Find backdoor activity on Windows machines |
| [Benign](Benign/) | Investigate suspicious process execution on an HR host |
| [ItsyBitsy](ItsyBitsy/) | Trace a C2 communication alert through network connection logs |
| [New Hire Old Artifacts](New%20Hire%20Old%20Artifacts/) | Hunt for intrusion activity in a newly onboarded customer's endpoint logs |
| [PS Eclipse](PS%20Eclipse/) | Investigate a ransomware-like event on a user's machine |
| [Conti](Conti/) | Investigate how attackers compromised an Exchange server with Conti ransomware |
| [Fixit](Fixit/) | Fix event boundaries, extract custom fields and analyse the logs |

### Network Traffic Analysis

| Lab | Focus | Main tools |
| --- | --- | --- |
| [TShark Challenge I: Teamwork](TShark%20Challenge%20I%3A%20Teamwork/) | Investigate a suspicious domain from a capture | TShark, VirusTotal |
| [TShark Challenge II: Directory](TShark%20Challenge%20II%3A%20Directory/) | Follow a user's visit to a malicious file index | TShark, VirusTotal |
| [Extracted](Extracted/) | Recover what was exfiltrated from suspicious workstation traffic | Wireshark, decoding scripts |
| [The Crown Jewel](The%20Crown%20Jewel/) | Triage a reverse shell outbound connection alert | Wireshark, Splunk |
| [Meerkat](meerkat-lab/) | Confirm a Bonitasoft exploitation attempt (CVE-2022-25237) from Suricata alerts | Suricata, jq |

### Threat Intelligence, Detection Engineering and Alert Triage

| Lab | Focus |
| --- | --- |
| [Invite Only](Invite%20Only/) | Enrich flagged IPs, hashes and domains with threat intelligence |
| [Shadow Tracer](Shadow%20Tracer/) | Analyse a suspicious "updater" binary, extract IOCs and correlate EDR alerts |
| [Portal Drop](Portol%20Drop/) | Correlate a WAF alert, web access logs and EDR to decide on a web portal breach |
| [SigHunt](SigHunt/) | Write Sigma detection rules from incident response findings |

## Platforms

Most labs are from [TryHackMe](https://tryhackme.com) (SOC Level 1 and Level 2 paths). Meerkat is a [Hack The Box](https://www.hackthebox.com) Sherlock.

## Related Projects

- [endpoint-detection-lab](https://github.com/abdulrehmanashfaq/endpoint-detection-lab) — a home EDR/SIEM detection engineering lab with Wazuh, Sysmon and adversary emulation.
- [SOC-Analyst-Notes](https://github.com/abdulrehmanashfaq/SOC-Analyst-Notes) — study notes on network attacks, phishing, Windows logging, Active Directory, Microsoft 365 and cloud security.
