# SCOR Study Guide: Cisco SCOR 350-701 v2.0: Implementing and Operating Cisco Security Core Technologies

A free, open study guide for the **Cisco SCOR 350-701 v2.0: Implementing and Operating Cisco Security Core Technologies** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Security Concepts](#domain-1-security-concepts)
  - [Domain 2: Network Security](#domain-2-network-security)
  - [Domain 3: Cloud Security](#domain-3-cloud-security)
  - [Domain 4: Secure Service Edge](#domain-4-secure-service-edge)
  - [Domain 5: Endpoint Protection and Detection](#domain-5-endpoint-protection-and-detection)
  - [Domain 6: Network Access, Visibility, and Enforcement](#domain-6-network-access-visibility-and-enforcement)
- [How to study for SCOR](#how-to-study-for-scor)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | SCOR |
| Level | Professional |
| Questions | Not published |
| Time limit | 120 min |
| Passing score | Pass / fail |
| Format | Multiple choice, drag-and-drop and hands-on items |
| Exam fee | $400 |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [Cisco SCOR v2.0 (350-701) exam topics](https://learningnetwork.cisco.com/s/scor-v2-exam-topics) from Cisco.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Security Concepts](#domain-1-security-concepts) | 20% | 5 |
| 2 | [Network Security](#domain-2-network-security) | 25% | 6 |
| 3 | [Cloud Security](#domain-3-cloud-security) | 15% | 3 |
| 4 | [Secure Service Edge](#domain-4-secure-service-edge) | 10% | 2 |
| 5 | [Endpoint Protection and Detection](#domain-5-endpoint-protection-and-detection) | 15% | 3 |
| 6 | [Network Access, Visibility, and Enforcement](#domain-6-network-access-visibility-and-enforcement) | 15% | 4 |

That is 6 domains and 23 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Security Concepts

**Weight: 20%.** Threats and vulnerabilities (including AI and LLM weaknesses), phishing controls, cryptography and VPN types, threat intelligence, zero trust, defense in depth and security API scripts.

- [ ] **Attack threats, vulnerabilities and exploits**
  <br>Explain attack threats against on-premises, hybrid, and cloud environments such as viruses, trojans, DoS/DDoS, phishing, rootkits, man-in-the middle, malware, data breaches, insecure APIs, compromised credentials, PQC, and AI. Describe security vulnerabilities and exploits such as software bugs, weak and/or hardcoded passwords, OWASP top ten, missing encryption ciphers, buffer overflow, path traversal, cross-site scripting/forgery, SQL injection, and identification and prioritization using CVEs and CVSS scores.
  - 📖 Lesson: [SCOR Attack Threats, Vulnerabilities and Exploits: Malware to CVSS (350-701 1.1–1.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-attack-threats-vulnerabilities-cve-cvss/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Classify malware by how it spreads: a virus rides on files, a worm spreads by itself, a trojan hides inside wanted software; a rootkit hides by subverting the OS, so rebuild from trusted media rather than clean in place.
  - Must know: Name a DoS by the resource it exhausts: bandwidth (volumetric and amplification), state tables (SYN flood, half-open) or server workers (Slowloris, with ESTABLISHED connections and little traffic).
- [ ] **AI and LLM vulnerabilities and social engineering controls**
  <br>Describe vulnerabilities in AI/LLM models such as prompt injection, system prompt leakage, vector and embedding weaknesses, and supply chain. Describe the controls used to protect against phishing and social engineering attacks.
  - 📖 Lesson: [SCOR 350-701: AI and LLM Vulnerabilities and Phishing and Social Engineering Controls (Topics 1.3, 1.4)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-ai-llm-vulnerabilities-phishing-controls/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Direct prompt injection comes from the person chatting, indirect injection from content the model reads; neither can be fully prevented, so limit its impact with least privilege and human approval enforced outside the model.
  - Must know: A system prompt is not a secret and not a security control: keep credentials out of it and enforce authorization in code or at the data source.
- [ ] **Cryptography components and VPN deployment types**
  <br>Describe cryptography security components such as hashing, encryption, PKI, SSL, TLS, QUIC, MASQUE, IPsec, NAT-T IPv4 for IPsec, preshared key, certificate-based authorization, and post-quantum cryptography. Describe site-to-site and remote access VPN deployment types such as virtual tunnel interfaces, standards-based IPsec, SSL VPN, DMVPN, FlexVPN, and GETVPN.
  - 📖 Lesson: [SCOR 350-701: Cryptography, IPsec and VPN Deployment Types (Topics 1.5 and 1.6)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cryptography-ipsec-and-vpn-deployment-types/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: A hash proves integrity only; HMAC adds origin between key holders, and only a private-key digital signature gives non-repudiation. Sign with SHA-2, never SHA-1.
  - Must know: In a VPN, (EC)DH agrees keys, RSA or ECDSA proves identity, and AES encrypts traffic. Perfect forward secrecy needs a fresh DH exchange per rekey, and in IKEv2 a PFS mismatch shows up only at the first child SA rekey.
- [ ] **Security intelligence, zero trust and defense in depth**
  <br>Describe security intelligence authoring, sharing, and consumption. Describe zero trust architecture. Describe defense in depth strategy such as Secure Architecture for Everyone (SAFE).
  - 📖 Lesson: [SCOR 350-701: Threat Intelligence, Zero Trust and Defense in Depth (SAFE)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-threat-intelligence-zero-trust-defense-in-depth/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Strategic intelligence serves executives and long-term decisions; operational warns of a specific coming attack; tactical describes TTPs; technical is machine-readable indicators for tools.
  - Must know: STIX 2.1 is the JSON content (indicators, malware, sightings, relationships); TAXII 2.1 is the HTTPS API that carries it, starting at /taxii2/ discovery, then API roots, collections and objects.
- [ ] **Security appliance API scripts**
  <br>Interpret scripts used to call security appliances APIs in a language such as Python.
  - 📖 Lesson: [SCOR: Interpreting Python Scripts That Call Cisco Security APIs (1.10)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-python-scripts-security-appliance-apis/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: GET reads, POST to a collection creates (201 Created), PUT to an object URL replaces it, PATCH changes only the fields sent and DELETE removes it.
  - Must know: 401 means not authenticated (token missing, expired or in the wrong header); 403 means authenticated but not permitted, so a new token never fixes it.

### Domain 2: Network Security

**Weight: 25%.** Firewall and intrusion prevention, telemetry, Layer 2 and infrastructure security, management and hardening, AAA, and Cisco Secure Firewall (FTD) policies and VPNs.

- [ ] **Firewall and IPS solutions and security telemetry**
  <br>Describe network security solutions and deployment models that provide intrusion prevention and firewall capabilities. Describe security monitoring and telemetry technologies.
  - 📖 Lesson: [SCOR 350-701: Firewall and IPS Deployment Models and Security Telemetry (Topics 2.1 and 2.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-firewall-ips-deployment-netflow-telemetry/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Stateless filters judge each packet alone; stateful firewalls allow return traffic from the session table; NGFWs add application, URL, user and threat awareness for traffic hiding on allowed ports.
  - Must know: An IDS works on a copy and can only alert or reset after the fact; only an inline IPS can drop the one packet that carries an exploit, at the cost of latency and a failure point.
- [ ] **Network infrastructure and Layer 2 security**
  <br>Configure network infrastructure security methods (network segmentation using VLANs or SGTs; Layer 2 and port security; DHCP snooping; Dynamic ARP inspection; storm control; and defenses against MAC, ARP, VLAN hopping, STP, and DHCP rogue attacks).
  - 📖 Lesson: [SCOR 350-701: Layer 2 Security, DHCP Snooping, DAI, Port Security and SGT Segmentation (Topic 2.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-layer-2-security-dhcp-snooping-dai-port-security/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: A VLAN is not a security boundary until the routing point filters traffic; on an SVI, in means from that VLAN's hosts and out means toward them.
  - Must know: TrustSec SGACLs are written between groups and enforced at egress; SXP carries IP-to-SGT bindings from a speaker to a listener where inline tagging is not possible.
- [ ] **Management options, hardening and secure device management**
  <br>Select management options for network security solutions (single vs. multidevice manager, in-band vs. out-of-band, on-premises vs. cloud with Cisco Security Cloud Control). Describe CIS benchmarks for hardening devices such as Cisco Secure Firewall (FTD) and Cisco IOS XE. Configure secure network management of perimeter security and infrastructure devices such as SNMPv3, NetConf, RestConf, APIs, secure syslog, and NTP with authentication.
  - 📖 Lesson: [SCOR 350-701: Firewall Management Options, CIS Hardening, SNMPv3, NETCONF, Secure Syslog and NTP (Topics 2.4, 2.5, 2.7)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-secure-device-management-snmpv3-netconf-cis/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Device manager runs on one threat defense device (or an HA pair); clustering, shared policy across many firewalls and central events need a management center, on premises or cloud-delivered.
  - Must know: Cloud-delivered FMC is run and upgraded by Cisco in Security Cloud Control and needs threat defense 7.2 or later, but it deploys configuration from the cloud, so strict on-premises rules call for an on-premises FMC.
- [ ] **AAA with TACACS+ and RADIUS**
  <br>Troubleshoot AAA for device and network access such as TACACS+ and RADIUS.
  - 📖 Lesson: [SCOR AAA Troubleshooting: TACACS+ vs RADIUS for Device and Network Access (350-701 2.6)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-aaa-tacacs-plus-radius-troubleshooting/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: TACACS+ (TCP 49) encrypts the whole body (an MD5 pad that RFC 8907 calls obfuscation) and separates AAA, so it can approve and record each command; RADIUS (UDP 1812/1813) hides only the password and combines authentication with authorization.
  - Must know: Use TACACS+ for device administration and RADIUS for network access: only RADIUS carries EAP for 802.1X and wireless.
- [ ] **Secure Firewall access control and threat policies**
  <br>Implement access control policies, AVC, URL filtering, malware protection, and intrusion prevention using Cisco Secure Firewall (FTD).
  - 📖 Lesson: [SCOR Secure Firewall Access Control, AVC, URL Filtering, Malware and IPS Policies (350-701 2.8)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-secure-firewall-access-control-url-malware-ips/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Allow hands traffic to intrusion and file policies; Trust passes it without deep inspection; Monitor only logs and keeps matching; only Allow and Interactive Block rules take an intrusion or file policy.
  - Must know: Rules are first match, top down: put the specific exception above the broad rule it overrides, or the broad rule preempts it.
- [ ] **Secure Firewall VPNs and troubleshooting**
  <br>Configure site-to-site and remote access VPN using Cisco Secure Firewall (FTD) and Cisco Secure Client. Troubleshoot VPN tunnel establishment on Cisco Secure Firewall (FTD).
  - 📖 Lesson: [SCOR Secure Firewall (FTD) Site-to-Site and Remote Access VPN with Secure Client, and Tunnel Troubleshooting (350-701 2.9–2.10)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-secure-firewall-ftd-vpn-secure-client-troubleshooting/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Two sites = point to point; many branches to one center = hub and spoke; every site to every site with no transit = full mesh; a peer the management center does not manage = extranet endpoint.
  - Must know: Route-based (VTI) tunnels encrypt what is routed to the tunnel interface and carry BGP, OSPF or EIGRP; they need routes to the VTI and access rules both ways, because sysopt permit-vpn does not apply.

### Domain 3: Cloud Security

**Weight: 15%.** Shared responsibility, cloud models and security solutions, Multicloud Defense and Secure Workload, Splunk cloud log ingestion, workload security and DevSecOps.

- [ ] **Shared responsibility, cloud models and cloud security solutions**
  <br>Describe security responsibility within common Cloud Shared Responsibility Models. Select security capabilities, deployment models, cloud security frameworks, and policy management to secure the cloud. Select security solutions for cloud environments (public; private; hybrid; community cloud; NIST 800-145 SaaS, PaaS, and IaaS; and Cloud Access Security Broker).
  - 📖 Lesson: [SCOR Cloud Security: Shared Responsibility, NIST Cloud Models, Frameworks and CASB (350-701 3.1–3.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cloud-shared-responsibility-nist-models-casb/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: NIST SP 800-145's five essential characteristics are on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.
  - Must know: IaaS consumers control the OS, storage and applications (maybe host firewalls); PaaS consumers control their deployed apps and hosting settings; SaaS consumers control limited user settings.
- [ ] **Cloud network, application and data security with Splunk ingestion**
  <br>Describe network, application, and data security in cloud environments with solutions such as Cisco Multicloud Defense and Cisco Secure Workload. Configure Splunk to ingest cloud logging and monitoring data from other security solutions.
  - 📖 Lesson: [SCOR Cloud Network, Application and Data Security: Multicloud Defense, Secure Workload and Splunk Cloud Log Ingestion (350-701 3.4–3.5)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-multicloud-defense-secure-workload-splunk-cloud-logs/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Multicloud Defense = Cisco-hosted SaaS controller (onboarding, discovery, policy, logs) + gateways in the customer's own cloud accounts that inspect traffic inline; nothing is backhauled to Cisco, and AWS onboarding uses a cross-account IAM role, not access keys.
  - Must know: Discovery works before any gateway: inventory from the cloud APIs, traffic from VPC flow logs and DNS query logs. Tag-based dynamic address objects keep rules correct as instances change.
- [ ] **Workload security, eBPF and DevSecOps**
  <br>Describe application and workload security concepts including eBPF. Describe DevSecOps (Infrastructure as Code security, CI/CD pipeline, container orchestration, and secure software development).
  - 📖 Lesson: [SCOR 350-701: Workload Security, eBPF and DevSecOps (Topics 3.6 and 3.7)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-workload-security-ebpf-devsecops/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: eBPF runs verified, sandboxed programs in the kernel at hooks (tracepoints, kprobes, uprobes, XDP, tc) without kernel modules, reboots or application changes; maps share data with user space.
  - Must know: The verifier proves termination, bounds and initialised reads at load time and rejects unsafe programs even for root (bpf() fails with an error such as EACCES, plus the verifier log); it does not judge intent, so loading needs privilege (CAP_BPF with CAP_PERFMON for tracing, CAP_NET_ADMIN for networking).

### Domain 4: Secure Service Edge

**Weight: 10%.** SSE and SASE, Cisco Secure Access internet and private access, data loss prevention and AI guardrails, and Investigate scores.

- [ ] **SSE, SASE and Secure Internet Access**
  <br>Describe Security Service Edge (SSE) and Secure Access Service Edge (SASE). Configure Cisco Secure Access Secure Internet Access.
  - 📖 Lesson: [SCOR SSE and SASE: Cisco Secure Access Secure Internet Access (350-701 4.1–4.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-sse-sase-cisco-secure-access-internet-access/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: SSE is the cloud security stack (SWG, CASB, ZTNA, FWaaS/IPS, RBI, DLP); SASE is SSE plus SD-WAN networking. Path selection is always SD-WAN.
  - Must know: SASE replaces backhaul with local breakout to a nearby cloud PoP and one policy for branch and remote users; Cisco's SASE is Catalyst or Meraki SD-WAN plus Cisco Secure Access.
- [ ] **Secure Private Access, DLP and AI guardrails, and Investigate**
  <br>Configure Cisco Secure Access Secure Private Access. Configure data loss prevention and AI guardrails for secure internet access. Interpret Cisco Secure Access Investigate scores and indicators.
  - 📖 Lesson: [SCOR Secure Private Access, DLP, AI Guardrails and Investigate (350-701 4.3–4.5)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-secure-private-access-dlp-ai-guardrails-investigate/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Client-based ZTA is per application and user-initiated; browser-based ZTA serves unmanaged devices with no install; VPN as a service is for server-initiated flows, a unique endpoint IP and machine tunnels before sign-in. With both ZT and VPN enabled on a resource, users connect with zero trust.
  - Must know: Browser-based resources take a single FQDN or IP addresses, one port and HTTP/HTTPS, SSH or RDP; set SNI when one IP hosts several sites.

### Domain 5: Endpoint Protection and Detection

**Weight: 15%.** EPP and EDR, device management and posture, Cisco Secure Client and Malware Analytics, Cisco Secure Endpoint and Email Threat Defense.

- [ ] **EPP, EDR, device management and posture**
  <br>Describe Endpoint Protection Platforms (EPP) and Endpoint Detection and Response (EDR) solutions. Describe endpoint device management and asset inventory systems such as MDM. Describe endpoint posture assessment solutions to ensure endpoint security.
  - 📖 Lesson: [SCOR 350-701: EPP, EDR, MDM, Asset Inventory and Endpoint Posture (Topics 5.1 to 5.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-epp-edr-mdm-asset-inventory-posture/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: EPP prevents automatically before or at execution; EDR continuously records endpoint activity so analysts can hunt, scope and respond after prevention misses.
  - Must know: Offline plus polymorphic malware leaves local machine learning; fileless attacks need behavioural protection; fixed software sets suit allow-listing; device control blocks USB storage anywhere.
- [ ] **Cisco Secure Endpoint and Malware Analytics**
  <br>Describe endpoint protection and detection security with solutions such as Cisco Secure Client and Cisco Secure Malware Analytics. Configure endpoint antimalware protection using Cisco Secure Endpoint. Interpret Cisco Secure Endpoint malware detection events.
  - 📖 Lesson: [SCOR 350-701: Cisco Secure Endpoint, Secure Client and Malware Analytics (Topics 5.4 to 5.6)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cisco-secure-endpoint-malware-analytics/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Secure Client is one agent with modules: Umbrella Roaming Security blocks malicious domains off-network, NVM sends flow telemetry with process context to a collector, ISE Posture checks compliance, NAM manages 802.1X.
  - Must know: Secure Malware Analytics runs samples in a sandbox; red indicators are strong evidence, orange need assessment, grey add context; the PCAP is the traffic, and the appliance keeps samples on-premises.
- [ ] **Email security with Email Threat Defense**
  <br>Configure email security features with Cisco Security Email Threat Defense.
  - 📖 Lesson: [SCOR Cisco Secure Email Threat Defense: Configuring Email Security for Microsoft 365 (350-701 5.7)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-email-threat-defense-microsoft-365-configuration/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Journal mode analyses copies and remediates after delivery through Microsoft Graph; Gateway mode filters before delivery. Secondary Gateway keeps the MX on another gateway, Primary with Additional relays to another gateway after ETD, and Test Mode never delivers.
  - Must know: The Purview journal rule journals Everyone and All messages; the undeliverable journal reports address is never journaled, so use a mailbox ETD does not need to see.

### Domain 6: Network Access, Visibility, and Enforcement

**Weight: 15%.** Identity and secure access concepts, compliance, Cisco ISE 802.1X, MAB and CoA, exfiltration techniques, XDR and Splunk visibility, and Cisco Duo.

- [ ] **Identity, secure access concepts and device compliance**
  <br>Describe identity management and secure network access concepts such as guest services, profiling, posture assessment, and BYOD. Describe device compliance and application control.
  - 📖 Lesson: [SCOR Cisco ISE Guest Access, Profiling, Posture, BYOD and Device Compliance (350-701 6.1–6.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-ise-guest-profiling-posture-byod-compliance/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: An identity source sequence sets the order ISE looks accounts up in; identity groups classify users or endpoints. Authorization rules are first match, so the narrowest rules go on top.
  - Must know: Passive identity learns users from domain controller logons without 802.1X or an agent per PC; pxGrid shares user, group and session context, while SXP carries only IP-to-SGT bindings.
- [ ] **Cisco ISE: 802.1X, MAB and CoA**
  <br>Configure network access control mechanisms such as 802.1X and MAB with Cisco Identity Services Engine. Configure network access with CoA.
  - 📖 Lesson: [SCOR Cisco ISE 802.1X, MAB and Change of Authorization (CoA) Configuration (350-701 6.3–6.4)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-ise-802-1x-mab-coa-network-access-control/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Only EAP-TLS uses certificates on both sides; PEAP and EAP-FAST wrap a usually password-based inner method. TEAP chains machine and user in one exchange with the native Windows supplicant; EAP-FAST chaining needs Secure Client NAM, and MAR relies on a cached machine login.
  - Must know: For EAP-TLS, ISE needs the issuing CA in Trusted Certificates with Trust for client authentication, and a certificate authentication profile (field + AD store) to map the certificate to a user whose AD groups are selected on the join point.
- [ ] **Exfiltration, visibility and SIEM/SOAR with Splunk and XDR**
  <br>Explain exfiltration techniques such as DNS tunneling, HTTPS, email, FTP/SSH/SCP/SFTP, ICMP, Messenger, IRC, NTP, and cloud storage. Describe network visibility and enforcement using telemetry and native AI/ML capabilities with XDR and SIEM/SOAR platforms such as Splunk and Cisco XDR. Describe managing, orchestrating, and automating security information and events with Splunk.
  - 📖 Lesson: [SCOR Exfiltration Techniques, Cisco XDR and Splunk SIEM/SOAR (350-701 6.5, 6.6, 6.8)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-exfiltration-cisco-xdr-splunk-siem-soar/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: DNS tunneling shows as many unique, long, high-entropy subdomains of one parent domain with heavy TXT or NULL use; block it at the DNS layer on what the resolvers forward (Secure Access DNS Tunneling VPN category).
  - Must know: Close ICMP and NTP covert channels by letting only designated servers speak the protocol outward; NTP authentication and monlist blocking do not stop them.
- [ ] **Cisco Duo in a zero-trust architecture**
  <br>Describe Cisco Duo in a zero-trust security architecture (Trust Monitor, MFA, Device Trust, health checks, Adaptive Access policies, SSO, and CII).
  - 📖 Lesson: [SCOR Cisco Duo in Zero Trust: MFA, Device Trust, Adaptive Access, SSO and Identity Intelligence (350-701 6.7)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cisco-duo-zero-trust-mfa-device-trust/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
  - Must know: Duo applies zero trust at the application login: verify the user (MFA), the device (Trusted Endpoints, Duo Desktop) and the context (Adaptive Access), every time. ISE does the same for network access and can send a CoA; Duo allows, prompts or blocks.
  - Must know: WebAuthn security keys and passkeys are phishing-resistant because the response is bound to the real site's origin. SMS and phone callback follow the phone number (SIM swap) and spend telephony credits; Duo Mobile passcodes work offline.

## How to study for SCOR

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [SCOR revision notes](https://www.savemycert.com/revision/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide), free with an account.
2. **Practice straight after reading.** Answer [SCOR practice questions](https://www.savemycert.com/practice/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [SCOR mock exam](https://www.savemycert.com/mocks/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [SCOR cheat sheet](https://www.savemycert.com/cheat-sheet/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked SCOR questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Cisco SCOR v2.0 (350-701) exam topics](https://learningnetwork.cisco.com/s/scor-v2-exam-topics): the official source (Cisco)
- [SCOR certification overview](https://www.savemycert.com/certifications/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)
- [SCOR revision notes](https://www.savemycert.com/revision/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide): every lesson, free with an account
- [SCOR practice questions](https://www.savemycert.com/practice/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide): with an explanation on every option
- [SCOR mock exams](https://www.savemycert.com/mocks/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [SCOR cheat sheet](https://www.savemycert.com/cheat-sheet/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Cisco. Cisco SCOR 350-701 v2.0: Implementing and Operating Cisco Security Core Technologies and SCOR are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
