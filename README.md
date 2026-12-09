# Bank Cyber Defense Plan: CISO Board Report and Defensive Cyber Operations Plan

A security strategy for **Bayline Financial**, a fictional regional bank with a headquarters data center, a disaster recovery site, 25 branches, and 120 off-site ATMs. Written from the perspective of the bank's Chief Information Security Officer (CISO).

> **Result:** A 23-page board report and operations plan that makes the business case for three security investments (SD-WAN, zero trust network access, and an AI-assisted SOC), backed by a MITRE ATT&CK threat assessment, a scored risk matrix, a SOC staffing model, and KPIs/KRIs to prove the investment is working.
>
> 📄 **[Read the full report (PDF)](docs/CISO-Board-Report-and-Defensive-Cyber-Operations-Plan.pdf)**

## Skills demonstrated

- Security architecture: SD-WAN, zero trust network access (ZTNA), SASE, network segmentation
- Security operations: SIEM/SOAR, SOC tiers and tooling, MSSP vs. in-house trade-offs
- Threat intelligence: threat actor profiling, MITRE ATT&CK mapping, indicators of compromise
- Risk management: NIST SP 800-30 risk assessment and a likelihood × impact risk matrix
- Incident response and continuity: NIST SP 800-61r3, COOP/DR, backup and patching strategy
- Compliance awareness: PCI DSS 4.0, FDIC 36-hour incident notification, information sharing
- Executive communication: justifying security spend in business terms

## The problem

The bank runs a legacy **MPLS hub-and-spoke** network. Every branch and ATM backhauls traffic, including Microsoft 365, through headquarters, and remote staff and vendors connect through a traditional VPN that drops them onto a flat internal network. Once an attacker is inside, little stops lateral movement, and the security team has limited visibility into it.

## The proposal

| Initiative | Recommendation | What it fixes |
|---|---|---|
| **1. SD-WAN** | Prisma SD-WAN: encrypted IPsec overlay across MPLS, broadband, and LTE/5G, with segments for teller, PCI/ATM, IoT, and guest traffic | Unencrypted, flat, expensive MPLS backhaul; slow site rollouts; single points of failure |
| **2. Zero trust network access** | Prisma Access ZTNA with phishing-resistant MFA and device posture checks (~$200K/yr) | VPN access to the whole network; exposed remote-access portals; uncontrolled vendor access |
| **3. AI-assisted SOC** | Microsoft Sentinel (SIEM + SOAR), Defender XDR, and Security Copilot (~$350K/yr) | Alert overload, slow detection, thin weekend coverage when ATM cash-outs happen |

## Architecture

![Proposed SD-WAN overlay/underlay architecture with integrated ZTNA](images/sd-wan-ztna-architecture.png)

Blue lines are encrypted overlay tunnels, gray lines are underlay transports, gold dashed lines are policy distribution, green lines are traffic inspected by the security service edge, and red dotted lines are log feeds to the SIEM. Diagram built with Graphviz.

## Threat assessment

Threat actors covered: financially motivated criminals (ransomware, ATM cash-out crews), nation-states (China's Volt Typhoon and Salt Typhoon, North Korea's Lazarus Group, Iran), hacktivists, insiders including fraudulent remote hires, and third-party suppliers.

Likely techniques mapped to **MITRE ATT&CK**:

| Tactic | Technique | How it could hit the bank |
|---|---|---|
| Initial Access | Phishing (T1566) | Credential-harvesting emails or help-desk vishing |
| Initial Access | Exploit Public-Facing Application (T1190) | Unpatched SharePoint, VPN, or Cisco IOS XE flaws |
| Initial Access / Persistence | Valid Accounts (T1078), External Remote Services (T1133) | Stolen credentials on remote access without MFA |
| Credential Access | OS Credential Dumping: NTDS (T1003.003) | Copying the Active Directory database |
| Lateral Movement | Remote Services (T1021) | RDP/SMB from a workstation to core systems |
| Command and Control | Application Layer Protocol (T1071), Protocol Tunneling (T1572) | Reverse shells hidden in DNS or HTTPS traffic |
| Impact | Data Manipulation (T1565), Financial Theft (T1657) | Raising ATM limits before a coordinated cash-out |
| Impact | Data Encrypted for Impact (T1486), Network DoS (T1498) | Ransomware on core banking; DDoS on online banking |

The full report also lists specific indicators of compromise for the SOC to watch, including exploited CVEs, `ntdsutil`/`vssadmin` abuse, off-hours ATM limit changes, and MFA fatigue patterns.

## Risk matrix

Scored with NIST SP 800-30: likelihood (1–5) × impact (1–5).

| Threat | Likelihood | Impact | Score | Rating |
|---|---|---|---|---|
| Phishing and account takeover | 5 | 4 | 20 | High |
| Ransomware against core banking | 4 | 5 | 20 | High |
| Exploited internet-facing systems | 4 | 5 | 20 | High |
| ATM cash-out | 3 | 5 | 15 | High |
| Third-party / supply chain compromise | 3 | 4 | 12 | Medium |
| Malicious insider or fraudulent remote hire | 3 | 4 | 12 | Medium |
| Nation-state pre-positioning | 2 | 5 | 10 | Medium |
| DDoS against online banking | 3 | 3 | 9 | Medium |
| Physical ATM tampering | 2 | 3 | 6 | Low |

## SOC design

- **Roles:** SOC manager, Tier 1 analysts, Tier 2 incident responders, Tier 3 threat hunters and forensics, threat intelligence analyst, detection/SOAR engineers, vulnerability management analyst.
- **Tools:** SIEM, SOAR, EDR/XDR, network detection (Zeek, Suricata), threat intelligence platform (MISP), vulnerability scanning (OpenVAS, Tenable), forensics (Velociraptor, Wireshark), case management.
- **Staffing model:** a co-managed hybrid. An MSSP covers overnight and weekend Tier 1 monitoring, while an in-house team handles Tier 2/3, threat intelligence, and detection engineering.

## Measuring success

Priority metrics, each tied to a top risk and a funding request:

| Metric | Type | Why it matters |
|---|---|---|
| Mean time to detect / respond (MTTD, MTTR) | KPI | Dwell time is the biggest driver of breach cost |
| Age of open CISA KEV vulnerabilities on internet-facing systems | KRI | These flaws are already being exploited |
| Privileged accounts without phishing-resistant MFA | KRI | Stolen credentials are the most common way in |
| Log source coverage | KPI | The SOC can't detect what it can't see |

## Frameworks and standards referenced

MITRE ATT&CK · NIST SP 800-30r1 · NIST SP 800-61r3 · NIST SP 800-207 (Zero Trust) · NIST SP 800-55v1 · NIST CSF 2.0 · MEF 70 (SD-WAN) · PCI DSS 4.0 · FDIC incident notification rule · CISA KEV catalog · FS-ISAC

## Related work

- [Passive IDS Sensor: Suricata + Zeek](https://github.com/Chukad21/Network-Sensor-Deployment): a hands-on build of the network detection layer this plan calls for.

## Author

**Chukwuma Aduaka** (Chukad21) · CompTIA Network+ certified. Bayline Financial is a fictional organization; costs are planning estimates.
