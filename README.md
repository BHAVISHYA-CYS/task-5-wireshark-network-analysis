# Task 5: Capture and Analyze Network Traffic Using Wireshark

**Objective:** Capture live network packets and identify basic protocols.

**Tool:** Wireshark

## Steps
1. Started a capture on my active network interface.
2. Generated traffic using nslookup, ping and curl.
3. Stopped the capture and filtered packets by protocol.
4. Saved the capture as `task5_capture.pcap`.

## Protocols identified
| Protocol | Filter | What it does |
|---|---|---|
| DNS | `dns` | Resolves domain names to IP addresses |
| ICMP | `icmp` | Carries ping requests and replies |
| TCP | `tcp` | Provides reliable, connection-based delivery |
| HTTP | `http` | Carries unencrypted web traffic |
| TLS | `tls` | Encrypts web traffic (HTTPS) |

## Findings
- DNS, ICMP and TCP packets were visible using display filters.
- HTTP content is readable in a capture, while TLS content is encrypted.

## Files
- `task5_capture.pcap`: packet capture
- `.png` files: screenshots of the filtered packets
