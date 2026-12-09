# DNS Traffic Investigation

## Project Overview
**Category:** Network Analysis / SOC Fundamentals  
**Tool:** Wireshark  
**Interface:** Wi-Fi (en0)  
**Operating System:** macOS

## Objective
Capture and analyze DNS traffic to understand domain lookups, identify DNS queries and responses, and examine returned DNS records.

## Tools Used
- Wireshark
- macOS
- Web browser
- DNS display filter: `dns`

## Investigation Steps
1. Started a packet capture on Wi-Fi (en0).
2. Visited https://example.com to generate network traffic.
3. Applied the DNS display filter.
4. Identified DNS queries and responses.
5. Inspected DNS transaction details and answer records.
6. Observed additional domain lookups.

## Findings

### 1. DNS Query for example.com
Observed DNS queries for `example.com`, including A and HTTPS record queries.

### 2. DNS Response
The A-record response showed:
- Transaction ID: `0x54c0`
- Response status: No error
- Answer records: 2
- Response time: 6.168 milliseconds
- IPv4 address visible in packet list: `172.66.147.243`

### 3. Additional Domain Lookup
Observed a lookup for `sug.privacyguardiansearch.com`.

This domain was recorded for further investigation. Its presence alone does not establish malicious activity.

### 4. Encrypted Traffic
The capture also contained encrypted traffic involving TCP port 443.

## Security Observations
- DNS queries reveal requested domain names.
- DNS responses provide records used to locate network services.
- HTTPS encryption limits visibility into application content.
- Unexpected domain lookups may warrant additional investigation.

## Conclusion
This investigation demonstrated how Wireshark can capture and analyze DNS traffic, distinguish queries from responses, inspect answer records, and identify additional domains for review.

## Skills Demonstrated
- Network traffic analysis
- DNS investigation
- Wireshark filtering
- Packet inspection
- Basic SOC investigation
- Security documentation

## Evidence
Screenshots are maintained in the `evidence/` folder.
