![Awesome Enterprise Security Management Banner](assets/banner.svg)

# 🛡️ Awesome Enterprise Security Management

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://disoord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Enterprise-Security-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Security-Management?style=flat-square&logo=github" alt="GitHub_Stars"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Enterprise-Security-Management/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of Enterprise Security Management SaaS Platforms & Open-Source GitHub Projects**  
*Focused on SIEM & XDR Security Operations, Identity & Access Management (IAM/IGA), Zero-Trust Network Access (ZTNA) & Perimeter Firewalls (NGFW), Email & Phishing Defense, Secrets Management, Threat Intelligence, and SOAR*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial cybersecurity platforms** and **open-source security projects** for **Enterprise Security Management**. These platforms, defensive agents, and security control planes govern organizational security posture end to end—combining SIEM/XDR threat detection, Endpoint Detection and Response (EDR), Identity and Access Management (SSO/MFA/IGA), Zero-Trust Network Access (ZTNA), Next-Generation Firewalls (NGFW), secure email gateways, and automated SOAR incident response.

**Keywords:** `enterprise-security`, `cybersecurity`, `siem`, `xdr`, `edr`, `iam`, `iga`, `zero-trust`, `ztna`, `ngfw`, `soar`, `threat-intelligence`, `open-source-security`, `awesome-list`.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🌐 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global enterprise security and cybersecurity market is estimated at **$244 billion to $302 billion in 2026** (with Gartner projecting ~$244B in enterprise information security spending and Grand View Research valuing the broader market at $302B). The sector is **moderately fragmented with strong platformization consolidation**: while thousands of specialized point-solution vendors exist across IAM, SIEM, EDR, and email defense, large multi-pillar platforms (Microsoft, Palo Alto Networks, CrowdStrike, Cisco/Splunk, Fortinet) are capturing increasing market share as enterprises consolidate vendors.

---

## 🌐 SaaS / Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Revenue |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender XDR & Microsoft Entra](https://microsoft.com)** | Unified enterprise security management suite integrating endpoint, identity, email/collaboration, and cloud workload protection with Security Copilot AI investigation. | Entra ID P1: $7/user/mo; Entra ID P2: $10/user/mo; Defender Suite for Business Premium: $10/user/mo; Defender Suite Add-on (E3): $12/user/mo | Entra ID Free: $0 forever (basic directory, SSO, MFA); Entra External ID: up to 50,000 MAUs/mo; 30-day free trial for Defender XDR & Entra P1/P2 (credit card required) | $331.8B (Microsoft FY26) |
| **[Oracle Corporate Security (OCI Cloud Guard, Data Safe & Identity)](https://oracle.com)** | Enterprise cloud and database security management suite offering automated Cloud Security Posture Management (CSPM), database activity auditing, data masking, and Identity Governance. | OCI IAM & Cloud Guard: $0 included with OCI; Data Safe: free up to 1M audit records/mo/target, overage billed per million records | Always Free: core OCI IAM & Cloud Guard; Data Safe: 1M audit records/mo per target database; 30-day OCI Free Trial with $300 credit | $67.4B (Oracle FY26) |
| **[Splunk Enterprise Security & SOAR (Cisco)](https://splunk.com)** | Industry-benchmark enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform for high-scale log correlation, threat hunting, and compliance reporting. | Base Splunk Cloud/Enterprise: ~$700–$2,000+/GB/day/year; ES add-on adds ~55%–100% to base ingest cost | Splunk Cloud: 14-day free trial (up to 5 GB/day); Splunk Enterprise self-hosted: 60-day trial (500 MB/day); ES Essentials: 30-day sales-assisted trial | $63.33B (Cisco FY26) |
| **[Palo Alto Networks (Strata, Prisma & Cortex)](https://paloaltonetworks.com)** | Comprehensive enterprise security portfolio uniting Next-Generation Firewalls (NGFW), Prisma Access SASE, Prisma Cloud CNAPP, and Cortex XSIAM/XSOAR autonomous security operations. | Cloud NGFW: from ~$1.50/hr; VM-Series: from ~$1.35/hr; Prisma Access/Cortex: annual per-user or per-endpoint/GB-day contracts | 14–30 day sales-assisted Proof of Concept (PoC) trial with scoped endpoints/users (no self-service free tier) | $11.48B (FY26) |
| **[Fortinet Security Fabric (FortiGate, FortiSIEM & FortiSASE)](https://fortinet.com)** | Integrated network and enterprise security architecture combining ASIC-accelerated NGFWs, SD-WAN, ZTNA, EDR, and centralized SOC analytics. | FortiGate 40F/60F hardware: from ~$400–$800 (~$850–$1,500 with FortiCare/FortiGuard); FortiSASE: ~$50–$90+/user/year (50-user min) | FortiGate-VM: permanent trial mode (with functional limits) or 30-day cloud VM trial; FortiSIEM/FortiSASE: 14–30 day sales-assisted PoC | $7.88B (FY26 TTM) |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | Cloud-native XDR, Endpoint Detection and Response (EDR), Cloud Security, Identity Protection, and Next-Gen SIEM platform powered by a single lightweight agent and threat intelligence. | Falcon Go: $59.99/device/year ($7.99/mo); Falcon Pro: $99.99/device/year ($14.99/mo); Falcon Enterprise: $184.99/device/year ($19.99/mo) | 15-day free trial (no credit card required; includes Falcon Prevent NGAV, Device Control, and optional EDR telemetry) | $4.81B (FY26) |
| **[Zscaler Zero Trust Exchange](https://zscaler.com)** | Cloud-native Security Service Edge (SSE) and Zero Trust Network Access (ZTNA) platform securely connecting users, devices, and workloads without legacy VPNs or exposed attack surfaces. | ZIA: from ~$72/user/year (~$8–$12/user/mo); ZPA: from ~$140/user/year (~$6–$10/user/mo); ZIA+ZPA Business bundle: ~$225–$281/user/year | 14–30 day sales-assisted Proof of Concept (PoC) trial for a limited subset of users (no self-service free tier) | $3.35B (FY26) |
| **[Okta Workforce & Customer Identity Cloud](https://okta.com)** | Enterprise Identity and Access Management (IAM) platform delivering Single Sign-On (SSO), adaptive phishing-resistant MFA, Identity Governance, and Privileged Access Management. | Workforce Starter: $6/user/mo; Core Essentials: $14/user/mo; Essentials: $17/user/mo ($1,500/yr minimum contract) | Workforce: 30-day free trial (up to 100 test users in sandbox); Customer Identity (Auth0): free forever up to 25,000 MAUs | $2.90B (FY26) |
| **[Proofpoint](https://proofpoint.com)** | Enterprise human-centric cybersecurity platform specializing in Secure Email Gateways (SEG), Business Email Compromise (BEC) defense, Data Loss Prevention (DLP), and security awareness training. | Proofpoint Essentials Business: ~$2.75–$3.93/user/mo; Advanced: ~$3.75–$5.37/user/mo; Professional: ~$5.33–$8.14/user/mo | 30-day free trial for Proofpoint Essentials (no credit card required; live mail-flow evaluation) | $2.45B ARR (FY25) |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous AI-driven cybersecurity platform uniting endpoint, cloud, identity, and AI-SIEM protection with real-time behavioral threat prevention and automated ransomware rollback. | Singularity Core: ~$69.99/endpoint/year (~$6/mo); Control: ~$79.99/endpoint/year (~$8/mo); Complete: ~$179.99/endpoint/year (~$12/mo) | 14–30 day partner/sales-assisted Proof of Concept (PoC) trial (no self-service free tier) | $1.00B (FY26) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Industry-standard CNCF open-source Identity and Access Management server providing enterprise SSO (OIDC/OAuth2/SAML), WebAuthn/FIDO2 MFA, LDAP/AD federation, and fine-grained RBAC.

- **[Infisical (`Infisical/infisical`)](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source secrets management, PKI, and dynamic credential platform safeguarding API keys, certificates, and database passwords across enterprise infrastructure.

- **[NetBird (`netbirdio/netbird`)](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source Zero Trust Network Access (ZTNA) and WireGuard-based peer-to-peer overlay networking platform eliminating public inbound firewall ports with identity-verified micro-segmentation.

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Modern, flexible open-source Identity Provider (IdP) and forward-auth reverse proxy featuring programmable Python authorization policies, SSO, SCIM provisioning, and passkey authentication.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source Zero-Trust Identity-Native Infrastructure Access and PAM platform replacing static SSH keys, VPNs, and database credentials with short-lived certificates and full session recording.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Flagship open-source XDR and SIEM platform unifying endpoint threat detection, log data analysis, file integrity monitoring (FIM), vulnerability detection, cloud security posture, and active response.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative open-source Intrusion Prevention System (IPS) and behavior-based threat intelligence engine that detects malicious IPs and shares blocklists across the community.

- **[Gophish (`gophish/gophish`)](https://github.com/gophish/gophish)** [![GitHub_Stars](https://img.shields.io/github/stars/gophish/gophish?style=social&color=white)](https://github.com/gophish/gophish/stargazers)  
  Open-source phishing simulation and security awareness training framework for enterprises and red teams to test and harden human-layer defenses.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation-backed open-source secrets management, encryption-as-a-service, and identity-based access control fork of HashiCorp Vault.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated cloud-native runtime security and threat detection engine using eBPF to monitor Linux kernel, container, and Kubernetes anomalies in real time.

- **[Zeek (`zeek/zeek`)](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Powerful open-source network security monitoring (NSM) framework generating rich, structured transaction logs for deep traffic forensics and threat hunting.

- **[Graylog (`Graylog2/graylog2-server`)](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Centralized log management and SIEM platform built for high-speed log ingestion, correlation alerts, and security operations dashboards.

- **[Suricata (`OISF/suricata`)](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance, multi-threaded open-source Intrusion Detection System (IDS), Intrusion Prevention System (IPS), and Network Security Monitoring engine.

- **[MISP (`MISP/MISP`)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Industry-standard open-source Threat Intelligence Platform (TIP) structuring, correlating, and streaming STIX/TAXII Indicators of Compromise (IoCs) across SIEMs, EDRs, and firewalls.

- **[OPNsense (`opnsense/core`)](https://github.com/opnsense/core)** [![GitHub_Stars](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers)  
  Enterprise-grade open-source FreeBSD-based Next-Generation Firewall (NGFW) and routing platform featuring stateful packet filtering, WireGuard/IPsec VPN, traffic shaping, and Suricata IDS/IPS.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub_Stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Open-source Governance, Risk, and Compliance (GRC) platform supporting ISO 27001, SOC 2, NIST CSF, DORA, and automated risk assessments.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source Digital Forensics and Incident Response (DFIR) and EDR platform using VQL (Velociraptor Query Language) to hunt threats and quarantine compromised hosts across global fleets.

- **[OpenZiti (`openziti/ziti`)](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Open-source programmable Zero Trust overlay network platform embedding zero-trust connectivity directly into applications and workloads.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) and SOAR case-management system tightly integrated with MISP and Cortex analyzers.

- **[Rspamd (`rspamd/rspamd`)](https://github.com/rspamd/rspamd)** [![GitHub_Stars](https://img.shields.io/github/stars/rspamd/rspamd?style=social&color=white)](https://github.com/rspamd/rspamd/stargazers)  
  Fast, modular open-source email filtering and anti-spam/anti-phishing gateway supporting DKIM, DMARC, SPF, and neural network classification.

- **[Evolveum midPoint (`Evolveum/midpoint`)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Enterprise-grade open-source Identity Governance and Administration (IGA) platform managing joiner/mover/leaver lifecycles, role mining, access certifications, and Segregation of Duties (SoD).

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in alphabetical/revenue/star order with accurate pricing, limits, and official links.
3. Submit a Pull Request!

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Security-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Security-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Security Management**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** it to customize for your security team
- 📢 **Sharing** it with fellow CISOs, SecOps engineers, and blue-team defenders
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

Pricing, free tier limits, and revenue figures are compiled from public vendor documentation and financial reports as of December 2026 and are subject to change. Always verify current terms directly with the respective vendor.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Security-Management&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Security-Management_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Security-Management_growth.svg">
  </picture>
</a>
