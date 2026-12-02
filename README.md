# SOC-001 | Network Reconnaissance Detection
A hands-on SOC analyst lab investigating authorized TCP port scanning from a Kali Linux VM to its Windows host over VMware VMnet8.

## Objectives
- Capture network traffic with Wireshark and identify reconnaissance indicators.
- Correlate Nmap output with TCP SYN requests and retransmissions.
- Interpret traffic statistics and document findings, limitations and response recommendations.

## Lab environment
| Component | Details |
|---|---|
| Scanner | Kali Linux — 192.168.65.131 |
| Target / capture host | Windows — 192.168.65.1 |
| Interface | VMware Network Adapter VMnet8 |
| Tools | Nmap 7.99, Wireshark |
| ATT&CK mapping | T1046 — Network Service Discovery (simulated) |

## Reproduction (owned lab only)
1. Start a Wireshark capture on VMnet8.
2. On Kali, run `ping -c 4 192.168.65.1` and inspect `icmp`.
3. Run `nmap -sT -Pn -p 1-1000 192.168.65.1`.
4. Apply the display filter:
   ```
   ip.src == 192.168.65.131 && ip.dst == 192.168.65.1 && tcp.flags.syn == 1 && tcp.flags.ack == 0
   ```
5. Examine TCP retransmissions, Conversations (TCP, limited to display filter) and I/O Graphs (1-second intervals).
6. Save the original capture locally. Review and sanitize any evidence before publication.

## Observed results
- Nmap tested 1,000 TCP ports in 87.05 seconds; all were classified as filtered (520 no-response, 470 network-unreachable, 10 host-unreachable).
- Four ICMP echo requests were sent; no replies were observed in the supplied evidence.
- Ten visible SYN requests targeted ten different ports in approximately 5.5 ms.
- Wireshark displayed 800 TCP conversations matching the one-way SYN filter. This is not a count of unique ports.
- The I/O graph showed sustained filtered activity during the scan. Its largest overall traffic spike is not attributed to the scan.

## Evidence
| Screenshot | Description |
|---|---|
| [ICMP traffic](screenshots/01-icmp-traffic.png) | Initial connectivity check |
| [Nmap results](screenshots/02-nmap-scan.png) | Scan outcome |
| [TCP SYN and retransmissions](screenshots/03-tcp-syn-and-retransmissions.png) | Packet-level reconnaissance indicators |
| [TCP conversations](screenshots/04-tcp-conversations.png) | Filtered conversation statistics |
| [I/O graph](screenshots/05-io-graph.png) | Traffic activity over time |

See the [incident report](incident-report.md) for the investigation and recommended actions.

## Limitations
Manual detection only; no SIEM or IDS alert was generated or verified. The original PCAPNG has not been provided and is not included. Firewall causation and the source of unreachable errors have not been independently confirmed. This was an authorized simulation, not an actual compromise.

## References
- [MITRE ATT&CK T1046](https://attack.mitre.org/techniques/T1046/)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
