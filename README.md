 Network Security Monitoring
A hands-on project focused on monitoring network traffic, detecting suspicious activity, and performing alert triage using industry-standard blue team tools.

🎯 Objectives
Capture and analyze live network traffic to identify threats
Detect anomalies such as port scans, ARP spoofing, brute-force attempts, and unusual DNS queries
Correlate network events using SIEM platforms
Document findings with evidence and recommended countermeasures

🛠️ Tools Used
Tool	Purpose
Wireshark	Packet capture and traffic analysis
Nmap	Network scanning and host discovery
Splunk	SIEM — log ingestion, correlation, dashboards
Wazuh	SIEM — agent-based threat detection
GNS3	Network topology simulation
Kali Linux	Attack simulation environment

📋 Methodology
1. Environment Setup
Simulated a small network in GNS3 with multiple hosts (Windows + Linux)
Configured Splunk/Wazuh to receive logs from endpoints and network devices
2. Traffic Capture
Used Wireshark to capture packets on the network interface
Filtered traffic by protocol (TCP, UDP, DNS, HTTP, ICMP) to isolate relevant flows
3. Attack Simulation & Detection
Simulated port scanning from an attacker host → detected via Wireshark and Nmap scan signatures
Simulated ARP spoofing → identified duplicate ARP replies in Wireshark
Simulated brute-force SSH login → detected via repeated failed authentication in Splunk
4. Alert Triage
Reviewed generated alerts in Splunk/Wazuh
Classified each as True Positive, False Positive, or Benign
Escalated actionable alerts with documentation
5. Reporting
Documented findings with packet-level evidence
Provided risk ratings and recommended firewall/IDS rules

📁 Repository Structure

network-security-monitoring/
├── README.md
├── reports/
│   └── monitoring-report-template.md   # Sample incident/monitoring report
└── notes/
    └── methodology-notes.md            # Step-by-step methodology reference

📌 Key Findings (Sample)
Finding	Detection Method	Severity	Recommended Action
SYN Port Scan detected	Wireshark — TCP SYN flood pattern	Medium	Enable firewall rate-limiting on ingress
ARP Spoofing attempt	Wireshark — duplicate ARP replies	High	Enable Dynamic ARP Inspection (DAI) on switches
SSH Brute-force (15 attempts)	Splunk — failed auth correlation	High	Implement fail2ban / account lockout policy
Anomalous DNS query volume	Wireshark DNS filter	Medium	Investigate host, consider DNS sinkholing

🧠 Skills Demonstrated
Network traffic analysis and packet inspection
SIEM alert correlation and triage
Attack pattern recognition (scan, spoof, brute-force)
Incident documentation and reporting

📄 Reports
See the `/reports` folder for detailed report templates and findings documentation.

This project was completed as part of hands-on cybersecurity training and self-directed learning.
