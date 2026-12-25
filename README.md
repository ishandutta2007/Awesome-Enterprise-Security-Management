# Awesome-Enterprise-Security-Management

# Top Enterprise Security Management Ecosystem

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

- **[Oracle Corporate Security (OCI Cloud Guard, Data Safe & Identity)](https://oracle.com)**  
  Enterprise cloud and database security management suite offering automated Cloud Security Posture Management (CSPM), database activity auditing, data masking, and Identity Governance.

- **[CrowdStrike Falcon](https://crowdstrike.com)**  
  Cloud-native XDR, Endpoint Detection and Response (EDR), Cloud Security, Identity Protection, and Next-Gen SIEM platform powered by a single lightweight agent and threat intelligence.

- **[Palo Alto Networks (Strata, Prisma & Cortex)](https://paloaltonetworks.com)**  
  Comprehensive enterprise security portfolio uniting Next-Generation Firewalls (NGFW), Prisma Access SASE, Prisma Cloud CNAPP, and Cortex XSIAM/XSOAR autonomous security operations.

- **[Okta Workforce & Customer Identity Cloud](https://okta.com)**  
  Enterprise Identity and Access Management (IAM) platform delivering Single Sign-On (SSO), adaptive phishing-resistant MFA, Identity Governance, and Privileged Access Management.

- **[Zscaler Zero Trust Exchange](https://zscaler.com)**  
  Cloud-native Security Service Edge (SSE) and Zero Trust Network Access (ZTNA) platform securely connecting users, devices, and workloads without legacy VPNs or exposed attack surfaces.

- **[Splunk Enterprise Security & SOAR (Cisco)](https://splunk.com)**  
  Industry-benchmark enterprise SIEM and Security Orchestration, Automation, and Response (SOAR) platform for high-scale log correlation, threat hunting, and compliance reporting.

- **[Microsoft Defender XDR & Microsoft Entra](https://microsoft.com)**  
  Unified enterprise security management suite integrating endpoint, identity, email/collaboration, and cloud workload protection with Security Copilot AI investigation.

- **[SentinelOne Singularity](https://sentinelone.com)**  
  Autonomous AI-driven cybersecurity platform uniting endpoint, cloud, identity, and AI-SIEM protection with real-time behavioral threat prevention and automated ransomware rollback.

- **[Fortinet Security Fabric (FortiGate, FortiSIEM & FortiSASE)](https://fortinet.com)**  
  Integrated network and enterprise security architecture combining ASIC-accelerated NGFWs, SD-WAN, ZTNA, EDR, and centralized SOC analytics.

- **[Proofpoint](https://proofpoint.com)**  
  Enterprise human-centric cybersecurity platform specializing in Secure Email Gateways (SEG), Business Email Compromise (BEC) defense, Data Loss Prevention (DLP), and security awareness training.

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
