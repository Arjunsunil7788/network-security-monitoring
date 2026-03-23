# Network Security Monitoring Report

**Date:** YYYY-MM-DD  
**Analyst:** Arjun S  
**Environment:** Simulated Lab (GNS3)  
**Tools Used:** Wireshark, Splunk, Wazuh, Nmap  

---

## 1. Executive Summary

> Brief description of what was monitored, the timeframe, and the overall security posture observed.

---

## 2. Scope

| Item | Details |
|------|---------|
| Network Range | 192.168.x.x/24 (simulated) |
| Hosts Monitored | Windows 10, Ubuntu Server |
| Duration | X hours |
| Monitoring Tools | Splunk, Wazuh, Wireshark |

---

## 3. Findings

### Finding 1 — [Title e.g., SSH Brute-Force Detected]

| Field | Details |
|-------|---------|
| **Severity** | High / Medium / Low |
| **Source IP** | x.x.x.x |
| **Destination IP** | x.x.x.x |
| **Protocol** | SSH / TCP / UDP |
| **Detection Method** | Splunk alert / Wireshark filter |
| **Time Detected** | HH:MM |

**Observation:**  
Describe what was observed in the traffic/logs.

**Evidence:**  
- Screenshot or packet filter used (e.g., `tcp.flags.syn==1 && tcp.flags.ack==0`)
- Splunk query used (e.g., `index=main "Failed password" | stats count by src_ip`)

**Risk:**  
Explain the potential impact if exploited.

**Recommendation:**  
Steps to remediate or mitigate.

---

### Finding 2 — [Title]

*(repeat structure above)*

---

## 4. Alert Triage Summary

| Alert | Classification | Action Taken |
|-------|---------------|--------------|
| Multiple failed SSH logins | True Positive | Documented, escalated |
| Unusual DNS query spike | True Positive | Flagged for investigation |
| ICMP ping sweep | Benign (internal scan) | Noted, no action |
| Repeated 404 errors | False Positive | Closed |

---

## 5. Recommendations

1. Enable fail2ban or account lockout policies on SSH-exposed hosts
2. Implement Dynamic ARP Inspection (DAI) on managed switches
3. Set up DNS query rate-limiting
4. Review and tighten firewall ingress/egress rules

---

## 6. Conclusion

> Summary of overall findings, risk level of the environment, and next monitoring steps.

---

*Report prepared by: Arjun S | Cybersecurity Analyst*
