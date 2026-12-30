# Active Directory Red Team & Blue Team Assessment

**Lab:** GOAD-Light (SevenKingdoms) — self-hosted AD red/blue teaming environment
**Tools:** CrackMapExec/NetExec, Impacket, Certipy, Mimikatz, Splunk (BOTS v1 dataset)

## Summary

Two parallel exercises on a self-built GOAD-Light Active Directory lab:

- **Red Team:** Assumed-breach AD penetration test across a two-domain forest
  (`sevenkingdoms.local` / `north.sevenkingdoms.local`). 18 findings identified,
  11 Critical, chained from an SMB null session to full Domain Admin and NTDS.DIT
  credential dump.
- **Blue Team:** Retrospective threat hunting in Splunk using the public BOTS v1
  dataset, reconstructing a real-world attack (Po1s0n1vy APT group) against
  `imreallynotbatman.com` — from scanner recon through webshell upload,
  brute-force login, and C2 communication.

## Attack Chain (Red Team)

1. SMB null session → plaintext password in AD `description` field
2. Lateral movement using leaked credential
3. Open SMB shares (read/write) + credentials in SYSVOL logon scripts
4. Kerberoasting + AS-REP Roasting (offline hash harvesting)
5. Constrained Delegation abuse → Administrator impersonation
6. Cross-domain LDAP enumeration
7. ADCS misconfigurations (ESC1, ESC8) → certificate-based Domain Admin
8. Unauthenticated file upload → Remote Code Execution
9. SeImpersonatePrivilege abuse → SYSTEM
10. Pass-the-Hash, Silver Ticket
11. DCSync → full domain credential dump (NTDS.DIT)

Full technical detail, evidence, and remediation for each of the 18 findings is
in the original report.

## Blue Team Investigation (Splunk / BOTS v1)

Reconstructed the Po1s0n1vy intrusion end-to-end:

| Step | Finding |
|---|---|
| Recon | Acunetix scanner identified by source IP + User-Agent |
| Exploitation | Joomla vulnerability → `agent.php` webshell uploaded |
| Brute-force | 412 unique passwords tried; successful login `admin / yellow` |
| Defacement | `poisonivy-is-coming-for-you-batman.jpeg` served from C2 infra |
| C2 | Dynamic DNS domain on port 1337, resolved to AWS-hosted IP |
| Malware | `3791.exe` identified and hash-validated via VirusTotal |
| Timeline | ~92 seconds between correct password found and successful login (indicates automated tooling) |

### IOCs

| Type | Value |
|---|---|
| Scanner IP | 40.80.148.42 |
| C2 IP | 23.22.63.114 |
| C2 domain | prankglassinebracket.jumpingcrab.com |
| Webshell URI | /joomla/agent.php |
| Malware SHA256 | 9709473ab351387aab9e816eff3910b9f28a7a70202e250ed46dba8f820f34a8 |

## Why this matters for SOC work

This exercise covers both sides of the same coin: understanding how an AD
environment gets compromised (red team) directly informs what to detect and
how to write SIEM correlation rules (blue team) — including concrete detection
logic for Kerberoasting, DCSync, Pass-the-Hash, and webshell execution
patterns, documented in the full report.

## Full Report

[Download the original PDF](./SevenKingdoms_RedTeam_BlueTeam_Report.pdf)
