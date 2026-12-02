# Incident Investigation Report | SOC-001
**Classification:** True positive — authorized reconnaissance simulation  
**Severity:** Low (lab context)  
**Date:** 2026-12-02 (as shown in supplied lab evidence)  
**Status:** Manual investigation documented; original packet capture pending archival.

## Executive summary
A TCP connect scan was executed from Kali Linux (192.168.65.131) against the owned Windows lab host (192.168.65.1) using VMware VMnet8. Wireshark captured rapid initial TCP SYN requests to multiple destination ports and retransmissions. Nmap classified all 1,000 tested ports as filtered. No successful compromise is demonstrated by the supplied evidence.

## Investigation details
| Field | Finding |
|---|---|
| Technique | TCP connect scanning; MITRE ATT&CK T1046 |
| Detection source | Wireshark manual analysis |
| Scan tool | Nmap 7.99 |
| Duration | 87.05 seconds (Nmap) |
| Scanned ports | 1–1000 TCP |
| Filtered | 1000: 520 no-response, 470 net-unreach, 10 host-unreach |
| Confirmed open / closed | None reported |
| TCP conversations | 800 under the incoming SYN display filter |

## Relative capture timeline
| Relative time | Event |
|---|---|
| 0–3.06 s | ARP exchange followed by four ICMP echo requests; no echo replies shown |
| 334.280855–334.286361 s | Frames 82–91: ten SYN requests to ten distinct destination ports |
| 335.288571 s onward | Visible SYN retransmissions, including to ports 110 and 587 |
| Approximately 334–410 s | Sustained filtered SYN traffic on I/O graph |
| Around 690 s | Overall traffic spike of approximately 66 packets/s; attribution unconfirmed |

Times are relative to capture start, not absolute wall-clock times. The Kali terminal and Windows clock may use different timezone settings.

## Analysis
The repeated connection attempts from one source to one destination across many destination ports in a short interval are consistent with reconnaissance. The ten visible destination ports are 113, 111, 587, 110, 23, 53, 22, 554, 139 and 256. Retransmissions corroborate unsuccessful connection attempts, but are not inherently malicious. The 800 filtered conversations are neither a unique-port count nor evidence of 800 successful connections.

The current one-direction filter excludes reverse-direction TCP responses. Filtering or reachability problems are plausible explanations for Nmap's results; Windows Firewall causation is not proven. The evidence does not establish that the host has no vulnerabilities.

## Response recommendations
In a real incident: verify the source and authorization, correlate with firewall and endpoint logs, review exposed services, and apply policy-based restrictions where appropriate. A network IDS could be configured to alert on many distinct destination ports from the same source in a short time window; tune thresholds against legitimate scanning and monitoring. No automated alert or containment action was performed in this lab.

## Evidence and outstanding tasks
Five supplied screenshots are stored in `screenshots/`. The original capture is not included; save it as `SOC-001-Network-Reconnaissance.pcapng`, retain a private copy, and sanitize any public evidence. Optionally verify reverse-direction SYN/ACK and RST responses and ICMP unreachable messages using the original capture before making stronger firewall claims.
