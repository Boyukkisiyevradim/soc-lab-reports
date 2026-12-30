# APT28 Threat Group: Cyber Kill Chain Analysis

**Model:** Lockheed Martin Cyber Kill Chain
**Framework:** MITRE ATT&CK
**Sources:** MITRE ATT&CK (G0007), CISA/FBI GRIZZLY STEPPE report, 2018 DOJ
indictment, CrowdStrike

## Summary

Case-study analysis of APT28 (Fancy Bear / Sofacy, MITRE G0007), a
Russian state-linked threat group, mapped against the Cyber Kill Chain using
the 2016 intrusion into the US Democratic National Committee (DNC) and
Democratic Congressional Campaign Committee (DCCC) as the reference incident.

Each of the seven kill chain stages is documented with:
- Evidence from the real incident
- Corresponding MITRE ATT&CK technique ID
- Confidence status (Confirmed vs. Analytical assessment)
- Detection methods and defensive countermeasures

## Kill Chain Mapping

| Stage | Evidence | MITRE ID | Status |
|---|---|---|---|
| 1. Reconnaissance | Target identification (not detailed in public sources) | T1589.001, T1598 | Analytical |
| 2. Weaponization | Lookalike webmail domain + credential-harvesting page | T1583.001 | Confirmed |
| 3. Delivery | Spearphishing emails with malicious links | T1598.003 | Confirmed |
| 4. Exploitation | User tricked into submitting credentials → DCCC access | T1204.001, T1078 | Confirmed |
| 5. Installation | DCCC → DNC pivot; CHOPSTICK (X-Agent) malware execution | T1199, T1218.011 | Confirmed |
| 6. Command & Control | HTTP/HTTPS C2, proxy relay through compromised hosts | T1071.001, T1090.002 | Partially confirmed |
| 7. Actions on Objectives | Document collection, email exfiltration, log deletion | T1005, T1083, T1119, T1560, T1114.002 | Confirmed |

## Key Analytical Notes

- Cyber Kill Chain and MITRE ATT&CK are separate models — mapping ATT&CK
  techniques to kill chain stages is an analytical judgment call, not a
  one-to-one standard. Disputed mappings are flagged explicitly in the
  full report (e.g., T1199 is technically an initial-access technique but
  mapped here to Installation since it represents lateral movement).
- Most damaging detection gap: credential theft at the Exploitation stage.
  **MFA is identified as the single most effective control** — it would
  have neutralized the stolen-credential vector entirely.
- Earliest reliable detection point: the Delivery stage (email gateway /
  phishing indicators), before any user interaction occurs.

## SOC Response Workflow (if credentials are compromised)

1. Identify the compromised account
2. Force password reset
3. Revoke active sessions
4. Enforce MFA and audit authentication activity
5. Investigate source IPs/domains
6. Determine blast radius (check adjacent/trusted networks)

## Tools Referenced for Detection

Wazuh, Splunk, Wireshark, Microsoft Defender for Endpoint, and standard
firewall/DNS logging — evaluated for their applicability to detecting each
kill chain stage.

## Sources

- MITRE ATT&CK — APT28 (G0007): https://attack.mitre.org/groups/G0007/
- CISA/FBI GRIZZLY STEPPE Report (Dec 2016)
- 2018 US DOJ Indictment (GRU officers)
- CrowdStrike — "Bears in the Midst" (DNC intrusion analysis)

## Full Report

[Download the original PDF](./APT28_Kill_Chain_Analysis.pdf)
