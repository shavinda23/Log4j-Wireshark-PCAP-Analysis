📌 Project Description

This project focuses on the analysis of a Log4j (Log4Shell) exploit attempt using Wireshark by examining a sample PCAP file. The objective of this task was to gain hands-on experience in identifying, analyzing, and understanding how a critical real-world vulnerability can be detected through network traffic analysis.

The Log4j vulnerability (CVE-2021-44228) is one of the most severe vulnerabilities discovered in recent years, allowing attackers to perform remote code execution (RCE) through malicious input injected into application logs. In this analysis, network packets were inspected to observe how attackers attempt to exploit this vulnerability using JNDI LDAP injection techniques embedded within HTTP headers.

Using Wireshark display filters, suspicious HTTP traffic was isolated and examined in detail. The analysis revealed exploit strings containing ${jndi:ldap://...} patterns, indicating Log4j exploitation attempts. Additionally, Base64-encoded payloads were extracted and decoded using CyberChef to uncover attacker commands and understand the intended malicious behavior.

To further validate the threat, external infrastructure involved in the attack was analyzed, including malicious IP address verification using VirusTotal. This helped confirm the presence of real malicious activity and reinforced the importance of threat intelligence in incident analysis.

🎯 Objectives of the Task

Analyze real network traffic related to a Log4j exploit attempt

Identify malicious patterns within HTTP headers

Understand attacker techniques used in Log4Shell exploitation

Practice packet-level investigation using Wireshark

Correlate network evidence with threat intelligence sources

🛠️ Tools & Technologies Used

Wireshark – Network traffic capture and analysis

PCAP files – Sample network traffic data

CyberChef – Decoding and payload analysis

VirusTotal – Malicious IP reputation verification

HTTP / LDAP protocols – Exploit traffic inspection

🧠 Skills & Knowledge Gained

Practical understanding of Log4j (Log4Shell) exploit behavior

Network-level detection of application-layer attacks

Use of Wireshark filters for efficient traffic analysis

Payload decoding and attacker command interpretation

Incident response and basic network forensics techniques

🚀 Career Relevance

This project strengthens essential skills required for Cybersecurity Analysts, SOC Analysts, and Blue Team roles. It demonstrates the ability to move beyond theory and analyze real attack traffic, which is critical for threat detection, incident response, and defensive security operations.