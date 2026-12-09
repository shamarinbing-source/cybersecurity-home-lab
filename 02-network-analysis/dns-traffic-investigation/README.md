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
## Investigation Findings

### 1. DNS Query Observations
- Applied the Wireshark display filter `dns` to isolate DNS traffic.
- Observed DNS queries for `example.com`.
- Observed both HTTPS (DNS type HTTPS) and A record queries.
- Observed DNS responses associated with the queries.

### 2. DNS Response Analysis
- The DNS response for `example.com` contained two answer records.
- An IPv4 A record was observed: `172.66.147.243`.
- The DNS response displayed the status `No error`.
- The observed response time was approximately 6.17 milliseconds.

### 3. Additional Domain Observed
- The capture also contained DNS requests for `sug.privacyguardiansearch.com`.
- This domain was recorded as an additional observation.
- No conclusion about malicious activity was made based on DNS traffic alone.

## Security Analysis

DNS monitoring helps security analysts identify domain lookups, investigate suspicious destinations, and understand how devices communicate with external services.

Unexpected or unfamiliar domains should be investigated using additional evidence, including domain reputation, endpoint activity, and related network connections.

## Security Recommendations

1. Monitor DNS queries for unusual or unexpected domains.
2. Investigate unfamiliar domains before classifying them as malicious.
3. Review DNS response records and associated IP addresses.
4. Correlate DNS activity with endpoint and firewall logs.
5. Preserve packet captures as investigation evidence.

## Conclusion

This investigation demonstrated how Wireshark can capture and filter DNS traffic, identify DNS queries and responses, and inspect returned records.

The exercise established a foundation for network traffic analysis and SOC investigations.

## Evidence

Screenshots documenting the packet capture, DNS queries, and DNS responses are included in this project folder.

## Skills Demonstrated

- Wireshark packet capture
- DNS traffic filtering and analysis
- DNS query and response inspection
- IPv4 A record identification
- Basic network security investigation
- Security documentation and evidence collection
