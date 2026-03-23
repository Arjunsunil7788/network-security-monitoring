# Network Security Monitoring — Methodology Notes

Personal reference notes for the monitoring workflow used in this project.

---

## Wireshark — Useful Filters

```wireshark
# Show only failed TCP connections (RST)
tcp.flags.reset == 1

# Detect SYN scans (no ACK)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# ARP — spot duplicate replies (possible spoofing)
arp.duplicate-address-detected

# DNS queries only
dns.flags.response == 0

# Filter by IP
ip.addr == 192.168.1.100

# Show HTTP traffic only
http

# Detect ICMP ping sweep
icmp.type == 8
```

---

## Nmap — Common Commands

```bash
# Host discovery
nmap -sn 192.168.1.0/24

# Full TCP scan with version + OS detection
nmap -sV -O -p- 192.168.1.100

# Quick scan top 1000 ports
nmap -sV 192.168.1.100

# Aggressive scan (use only on own lab)
nmap -A 192.168.1.100

# Save output to file
nmap -sV 192.168.1.100 -oN scan_output.txt
```

---

## Splunk — Useful Queries

```spl
# Failed login attempts grouped by source IP
index=main "Failed password" | stats count by src_ip | sort -count

# Brute-force detection (more than 10 failures in 5 min)
index=main "Failed password" | bucket _time span=5m | stats count by _time, src_ip | where count > 10

# All events from a specific host
index=main host="192.168.1.100"

# Top talkers (source IPs by event count)
index=main | stats count by src_ip | sort -count | head 10
```

---

## Wazuh — Key Alert Groups

| Rule Group | What It Detects |
|------------|----------------|
| `authentication_failed` | Failed login attempts |
| `authentication_success` | Successful logins (baseline) |
| `syscheck` | File integrity changes |
| `network` | Port scans, connection anomalies |
| `web` | Web attack patterns |

---

## Alert Triage Checklist

- [ ] What is the source IP? Is it internal or external?
- [ ] Is this a known/expected host?
- [ ] What time did this occur? Is it outside business hours?
- [ ] How many events? One-off or repeated pattern?
- [ ] Does the destination match a sensitive asset?
- [ ] Cross-check with other log sources (firewall, DNS, endpoint)
- [ ] Classify: True Positive / False Positive / Benign
- [ ] If True Positive — escalate and document

---

## GNS3 Lab Setup Notes

- Attacker VM: Kali Linux
- Target VMs: Windows 10, Ubuntu Server
- Network: Internal NAT / host-only adapter
- Splunk forwarder installed on both target VMs
- Wireshark captures taken from the GNS3 virtual switch interface
