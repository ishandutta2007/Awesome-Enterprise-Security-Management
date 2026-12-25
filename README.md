# Awesome-Enterprise-Security-Management

## Top Enterprise Security Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on SIEM & XDR Security Operations, Identity & Access Management (IAM/IGA), Zero-Trust Network Access (ZTNA) & Perimeter Firewalls, Email & Phishing Defense, Vulnerability Management & SOAR*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Security Management**. These platforms, defensive agents, and security control planes govern organizational security posture end to end—combining SIEM/XDR threat detection, Endpoint Detection and Response (EDR), Identity and Access Management (SSO/MFA/IGA), Zero-Trust Network Access (ZTNA), Next-Generation Firewalls, secure email gateways, and automated SOAR incident response.



**Examples** include Oracle Corporate Security (OCI Cloud Guard, Data Safe & IAM), CrowdStrike Falcon, Palo Alto Networks (Strata, Prisma & Cortex), Okta, Zscaler Zero Trust Exchange, Splunk Enterprise Security, Microsoft Defender XDR & Entra, SentinelOne Singularity, Fortinet Security Fabric, and Proofpoint (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, unified XDR/SIEM & EDR engines (Wazuh, Velociraptor, Graylog, OpenSearch Security Analytics), Identity & Access Management stacks (Keycloak, Authentik, Evolveum midPoint, Teleport), Zero-Trust & NGFW perimeter security (OpenZiti, NetBird, OPNsense, Suricata, CrowdSec), and email/phishing gateways (Rspamd, Proxmox Mail Gateway, Gophish) — ideal for CISOs, SecOps engineers, security architects, and blue-team defenders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  Flagship open-source XDR and SIEM platform unifying endpoint threat detection, log data analysis, file integrity monitoring (FIM), vulnerability detection, cloud security posture, and active response.



- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  

  Advanced open-source Digital Forensics and Incident Response (DFIR) and EDR platform using VQL (Velociraptor Query Language) to hunt threats and quarantine compromised hosts across global fleets.



- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  

  Industry-standard CNCF open-source Identity and Access Management server providing enterprise SSO (OIDC/OAuth2/SAML), WebAuthn/FIDO2 MFA, LDAP/AD federation, and fine-grained RBAC.



- **[Authentik (`goauthentik/authentik`)](https://github.com)**  

  Modern, flexible open-source Identity Provider (IdP) and forward-auth reverse proxy featuring programmable Python authorization policies, SSO, SCIM provisioning, and passkey authentication.



- **[Evolveum midPoint (`Evolveum/midpoint`)](https://github.com)**  

  Enterprise-grade open-source Identity Governance and Administration (IGA) platform managing joiner/mover/leaver lifecycles, role mining, access certifications, and Segregation of Duties (SoD).



- **[Teleport (`gravitational/teleport`)](https://github.com)**  

  Open-source Zero-Trust Identity-Native Infrastructure Access and PAM platform replacing static SSH keys, VPNs, and database credentials with short-lived certificates and full session recording.



- **[OpenZiti (`openziti/ziti`) & NetBird (`netbirdio/netbird`)](https://github.com)**  

  Open-source Zero Trust Network Access (ZTNA) and WireGuard-based peer-to-peer overlay networking platforms eliminating public inbound firewall ports with identity-verified micro-segmentation.



- **[OPNsense (`opnsense/core`)](https://github.com)**  

  Enterprise-grade open-source FreeBSD-based Next-Generation Firewall (NGFW) and routing platform featuring stateful packet filtering, WireGuard/IPsec VPN, traffic shaping, and Suricata IDS/IPS.



- **[Suricata (`OISF/suricata`) & Zeek (`zeek/zeek`)](https://github.com)**  

  Premier open-source Network Intrusion Detection/Prevention (IDS/IPS) and network traffic analysis engines emitting deep protocol telemetry (DNS, HTTP, TLS/JA4, SMB) for threat hunting.



- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  

  Collaborative open-source Intrusion Prevention System (IPS) and threat-intelligence engine analyzing logs to block malicious IPs across Linux firewalls, NGINX, Caddy, Traefik, and Cloudflare.



- **[Rspamd (`rspamd/rspamd`) & Proxmox Mail Gateway (`proxmox/pmg-api`)](https://github.com)**  

  High-performance open-source spam, phishing, and malware filtering engines protecting enterprise email gateways with SPF/DKIM/DMARC enforcement, fuzzy hashing, and ClamAV integration.



- **[Gophish (`gophish/gophish`)](https://github.com)**  

  Popular open-source phishing simulation and security awareness framework enabling corporate security teams to run realistic phishing assessments and measure employee resilience.



- **[Falco (`falcosecurity/falco`) & Tetragon (`cilium/tetragon`)](https://github.com)**  

  CNCF graduated cloud-native runtime security engines using Linux eBPF to detect and synchronously block anomalous syscalls, container escapes, and privilege escalation in the kernel.



- **[Trivy (`aquasecurity/trivy`) & OpenVAS (`greenbone/openvas-scanner`)](https://github.com)**  

  Comprehensive open-source vulnerability and configuration scanners auditing networks, OS packages, containers, Kubernetes clusters, IaC templates, and leaked secrets against CVE feeds.



- **[DefectDojo (`DefectDojo/django-DefectDojo`)](https://github.com)**  

  Leading open-source Application Security Posture Management (ASPM) and vulnerability management hub deduplicating findings across 150+ scanners with SLA risk scoring.



- **[Shuffle (`Shuffle/Shuffle`) & TheHive (`TheHive-Project/TheHive`)](https://github.com)**  

  Flagship open-source Security Orchestration, Automation, and Response (SOAR) and incident case-management platforms automating alert enrichment, firewall/EDR containment, and SOC workflows.



- **[MISP (`MISP/MISP`) & OpenCTI (`OpenCTI-Platform/opencti`)](https://github.com)**  

  Industry-standard open-source Threat Intelligence Platforms (TIP) structuring, correlating, and streaming STIX/TAXII Indicators of Compromise (IoCs) across SIEMs, EDRs, and firewalls.



- **[OpenBao (`openbao/openbao`) & Infisical (`Infisical/infisical`)](https://github.com)**  

  Open-source secrets management, encryption-as-a-service, and dynamic credential brokers safeguarding API keys, PKI certificates, and database passwords across enterprise infrastructure.



- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**
