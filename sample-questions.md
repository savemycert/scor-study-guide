# SCOR Sample Questions with Answers

20 worked practice questions for the **Cisco SCOR 350-701 v2.0: Implementing and Operating Cisco Security Core Technologies** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SCOR practice questions](https://www.savemycert.com/practice/cisco-scor-350-701/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide) on SaveMyCert.

## Question 1

*Security Concepts*

**An employee installs a free PDF converter from a download site. The converter works as advertised, but Secure Endpoint later shows the installer also dropped a service that opens an outbound connection to an attacker's server. Nothing indicates the program copied itself to other hosts. Which type of malware is this?** Choose one.

- **a.** A file-infecting virus attached to documents
- **b.** A logic bomb waiting for a trigger date
- **c.** A trojan disguised as legitimate software
- **d.** A worm that spreads between hosts on the network

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A virus inserts its code into other files or programs and spreads when they run; this installer did not infect other files.
- **b** ❌ A logic bomb stays dormant until a condition is met; this payload connected out immediately after installation.
- **c** ✅ A trojan hides a malicious payload inside software the user wants and installs willingly; here the working converter carried a backdoor service.
- **d** ❌ A worm propagates by itself to other systems; the scenario states the program did not copy itself anywhere.

**The concept.** Malware types are told apart by how they arrive and spread: a trojan relies on the user installing software that looks legitimate.

**Why this is correct.** The user deliberately installed a working, useful program that secretly carried a backdoor. That combination, a desirable cover function plus a hidden payload with no self-propagation, is the definition of a trojan. A worm would spread over the network by itself, a virus would attach to other files, and a logic bomb would wait for a trigger.

**How to reason it out**

1. Note how the malware arrived: the user installed a program they wanted.
2. Note that the program worked as advertised while also doing something hidden.
3. Check for spreading behaviour: none was seen, which rules out a worm or a virus.
4. Classify it as a trojan.

> **Exam tip:** Trojan = wanted software with a hidden payload; worm = spreads by itself; virus = rides on other files.

</details>

📖 Learn this topic: [SCOR Attack Threats, Vulnerabilities and Exploits: Malware to CVSS (350-701 1.1–1.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-attack-threats-vulnerabilities-cve-cvss/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 2

*Security Concepts*

**NetFlow from a branch shows one workstation opening TCP 445 connections to every address in three subnets within minutes. Within the hour, several of those hosts start scanning the same way, although none of their users opened an email or ran a file. Which type of malware BEST explains this pattern?** Choose one.

- **a.** A trojan that a user installed from a download site
- **b.** A virus that infects executable files on shared drives
- **c.** A rootkit that hides processes on the first workstation
- **d.** A worm that exploits a network service to self-propagate

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A trojan needs a user to install it on each host; here new hosts were infected with no user action.
- **b** ❌ A virus spreads when an infected file is run, which needs a user or process to execute it; no one ran anything on the new hosts.
- **c** ❌ A rootkit conceals an attacker's presence on a host; it does not explain other hosts being infected and scanning.
- **d** ✅ A worm scans for vulnerable services (here SMB on TCP 445) and copies itself to each target with no user action, and every new victim starts scanning in turn.

**The concept.** A worm is self-propagating malware: it exploits a network-reachable vulnerability and spreads without any user action.

**Why this is correct.** The decisive evidence is exponential spread with no user interaction: each infected host scans the subnet on the same service port and the hosts it reaches begin doing the same. That is worm behaviour (as with WannaCry over SMB). Viruses and trojans both depend on someone running a file, and a rootkit hides an infection rather than spreading it.

**How to reason it out**

1. Look at how the infection moved: host to host over TCP 445.
2. Check for user action: none on the newly infected hosts.
3. Recognise that each victim repeats the scan, so the code copies itself.
4. Conclude it is a worm exploiting a network service.

> **Exam tip:** Spreads on its own across the network with no clicks = worm.

</details>

📖 Learn this topic: [SCOR Attack Threats, Vulnerabilities and Exploits: Malware to CVSS (350-701 1.1–1.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-attack-threats-vulnerabilities-cve-cvss/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 3

*Security Concepts*

**A company's LLM assistant summarizes any web page a user links to. An attacker publishes a page containing white-on-white text that tells the model to end every summary with a link to a credential-harvesting site. Users who summarize the page receive that link. Which vulnerability does this show?** Choose one.

- **a.** System prompt leakage
- **b.** Training data and model poisoning
- **c.** Direct prompt injection
- **d.** Indirect prompt injection

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Nothing reveals the application's system prompt; the model is following instructions planted in retrieved content.
- **b** ❌ The model's weights were not changed; the instructions arrive at run time in the page being summarized.
- **c** ❌ Direct injection comes from the user typing instructions into the prompt; here the user is the victim and the instructions came from the web page.
- **d** ✅ The malicious instructions reach the model inside external content it processes, not from the user who is chatting.

**The concept.** Prompt injection alters an LLM's behaviour through crafted input. Direct injection comes from the user's own prompt; indirect injection hides instructions in external content the model reads, such as web pages, files or emails.

**Why this is correct.** The user only asked for a summary. The instructions that changed the output were hidden in the web page the model read, which is the definition of indirect prompt injection. Direct injection would need the user to type the instructions, leakage would expose the system prompt, and poisoning changes the model during training rather than at run time.

**How to reason it out**

1. Identify who supplied the malicious instructions: the attacker, through a page, not the chatting user.
2. Note that the instructions reached the model at run time inside processed content.
3. Match run-time instructions in external content to indirect prompt injection.

> **Exam tip:** Instructions hidden in content the model reads = indirect prompt injection; instructions typed by the user = direct.

</details>

📖 Learn this topic: [SCOR 350-701: AI and LLM Vulnerabilities and Phishing and Social Engineering Controls (Topics 1.3, 1.4)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-ai-llm-vulnerabilities-phishing-controls/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 4

*Security Concepts*

**An engineer needs a function that turns a router configuration file of any size into a short fixed-length value. The original file must not be recoverable from that value, and changing a single character must produce a completely different value. Which algorithm meets these requirements?** Choose one.

- **a.** AES-256 in GCM mode
- **b.** SHA-256
- **c.** Diffie-Hellman group 19
- **d.** RSA with a 2048-bit key

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ AES is a reversible symmetric cipher: anyone with the key recovers the file, and its output grows with the input.
- **b** ✅ SHA-256 is a one-way hash: any input yields a 256-bit digest, and a one-bit change alters about half of the output bits.
- **c** ❌ Group 19 is an elliptic-curve key agreement that derives a shared secret between two parties; it does not digest a file.
- **d** ❌ RSA is a reversible asymmetric algorithm used for signatures and key transport, not a fixed-length one-way digest.

**The concept.** A cryptographic hash maps input of any size to a fixed-length digest; it is one-way and shows an avalanche effect.

**Why this is correct.** The three requirements describe a hash function: fixed-length output, one-way (no key can reverse it) and a large change in output for a tiny change in input. SHA-256 is the SHA-2 hash that meets them. AES and RSA are encryption algorithms and are reversible by design, and Diffie-Hellman agrees keys between peers.

**How to reason it out**

1. Note the requirements: fixed-length output, not reversible, avalanche effect.
2. Match them to a hash function rather than a cipher or key agreement.
3. Pick the SHA-2 family member among the options.

> **Exam tip:** Fixed length plus one-way plus avalanche effect means a hash such as SHA-256, never a cipher.

</details>

📖 Learn this topic: [SCOR 350-701: Cryptography, IPsec and VPN Deployment Types (Topics 1.5 and 1.6)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cryptography-ipsec-and-vpn-deployment-types/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 5

*Network Security*

**A branch router filters traffic with an extended ACL on its WAN interface. Users report that replies to their outbound web requests are dropped unless the engineer adds a broad inbound entry permitting all TCP traffic from ports 80 and 443. Which kind of firewall would let the replies in without that inbound entry?** Choose one.

- **a.** The same extended ACL moved to the LAN interface in the outbound direction
- **b.** A static NAT translation that maps the inside hosts to public addresses
- **c.** A stateless packet filter that evaluates each packet against port rules
- **d.** A stateful firewall that records each connection in a session table

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Moving the same stateless ACL to another interface and direction still evaluates each packet alone and does not track sessions.
- **b** ❌ NAT changes addresses; it does not decide whether reply traffic is allowed and would still leave the ACL dropping it.
- **c** ❌ This is what the router ACL already is: it judges every packet on its own, so return traffic needs its own permit entry.
- **d** ✅ A stateful firewall records the outbound connection and automatically permits the matching reply packets, so no broad inbound rule is needed.

**The concept.** A stateful firewall keeps a connection (state) table and allows return traffic that belongs to a session started from the trusted side.

**Why this is correct.** Stateless filters, such as standard and extended ACLs, look at each packet's header in isolation, so the return half of a conversation must be explicitly permitted, which tends to open wide holes. A stateful firewall creates an entry when the inside host opens the connection and permits only the packets that match that entry. NAT and moving the ACL do not add connection tracking.

**How to reason it out**

1. Identify why replies are dropped: the filter does not know the replies belong to an allowed session.
2. Recall which firewall type remembers sessions.
3. Rule out options that keep per-packet evaluation or only translate addresses.
4. Choose the stateful firewall.

> **Exam tip:** Stateless = every packet judged alone; stateful = return traffic allowed because the session is tracked.

</details>

📖 Learn this topic: [SCOR 350-701: Firewall and IPS Deployment Models and Security Telemetry (Topics 2.1 and 2.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-firewall-ips-deployment-netflow-telemetry/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 6

*Network Security*

**A company's stateful firewall permits outbound TCP 443 for all users. The security team finds staff running a file-sharing client and a remote-access tool that both tunnel over TCP 443, and it also wants to block gambling sites by category. Which two capabilities does a next-generation firewall add that the current stateful rules lack? (Select TWO.)** Choose 2.

- **a.** Identifying the application in a flow whatever port it uses
- **b.** Tracking TCP sessions so that reply packets are allowed back in
- **c.** Permitting or denying flows by source, destination and port
- **d.** Translating inside addresses to one public address with PAT
- **e.** Filtering web requests by URL category and reputation

<details>
<summary>Show answer and explanation</summary>

**Answer: a, e**

- **a** ✅ Application visibility and control recognises the file-sharing and remote-access apps even though they ride on TCP 443.
- **b** ❌ Session tracking is what a stateful firewall already does; it cannot tell two apps on port 443 apart.
- **c** ❌ Five-tuple rules are the current stateful policy; every unwanted app here already matches the allowed port.
- **d** ❌ PAT hides inside addresses but makes no decision about which application or site is allowed.
- **e** ✅ URL filtering by category lets the NGFW block gambling sites, which port-based rules cannot express.

**The concept.** A next-generation firewall adds application, URL, user and threat awareness on top of stateful inspection.

**Why this is correct.** Both unwanted apps use TCP 443, so any rule built on ports and addresses either allows them all or breaks all HTTPS. An NGFW identifies the application inside the flow (AVC) and can match web traffic against URL categories and reputation. Session tracking, five-tuple rules and PAT are all features a classic stateful firewall already has.

**How to reason it out**

1. Note that the unwanted traffic uses an allowed port.
2. Separate what the stateful firewall already does (sessions, five-tuple rules, NAT).
3. Pick the features that look inside the flow: application identification and URL categories.

> **Exam tip:** If the threat hides on an allowed port, you need application and URL awareness, not another port rule.

</details>

📖 Learn this topic: [SCOR 350-701: Firewall and IPS Deployment Models and Security Telemetry (Topics 2.1 and 2.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-firewall-ips-deployment-netflow-telemetry/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 7

*Network Security*

**A laptop on an access port in VLAN 20 starts sending thousands of frames per second, each with a different random source MAC address. A minute later, a packet capture on that laptop shows unicast traffic exchanged between two other hosts in VLAN 20. What explains this?** Choose one.

- **a.** The switch's MAC address table is full, so it floods frames for unlearned destinations out every port in the VLAN
- **b.** The switch's ARP cache was poisoned, so it now forwards the two hosts' frames to the MAC address of the laptop
- **c.** The laptop's port became the spanning-tree root port, so traffic between the two hosts now passes through it
- **d.** The access port negotiated an 802.1Q trunk through DTP, so frames from every VLAN are now forwarded to the laptop

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Once the table is full, new legitimate addresses cannot be learned, and frames to unknown destinations are flooded like on a hub, so the attacker can capture them.
- **b** ❌ A Layer 2 switch forwards by its MAC address table, not by an ARP cache; ARP poisoning targets the hosts' caches and is not caused by random source MACs.
- **c** ❌ Root port election uses BPDUs, which the laptop is not sending, and a root port does not receive traffic between two other access hosts.
- **d** ❌ Trunk negotiation needs DTP frames, and a trunk would show other VLANs' traffic; random source MACs do not create a trunk.

**The concept.** MAC flooding (CAM table overflow) exhausts the switch's MAC address table so that unicast traffic is flooded.

**Why this is correct.** A switch learns each source MAC into a table of limited size. Flooding it with random source addresses fills the table, after which the switch cannot learn the real hosts' addresses and floods their unicast frames out every port in the VLAN, including the attacker's. ARP poisoning, DTP trunking and spanning-tree changes need different traffic (ARP replies, DTP frames, BPDUs) and produce different symptoms.

**How to reason it out**

1. Note the input: many frames with random source MACs.
2. Recall that source MACs fill the switch's MAC address table.
3. A full table means unknown-unicast flooding within the VLAN.
4. Match the symptom: the attacker sees other hosts' unicast frames.

> **Exam tip:** Random source MACs fill the CAM table, and a full table floods unicast to every port in the VLAN.

</details>

📖 Learn this topic: [SCOR 350-701: Layer 2 Security, DHCP Snooping, DAI, Port Security and SGT Segmentation (Topic 2.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-layer-2-security-dhcp-snooping-dai-port-security/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 8

*Network Security*

**A dental practice has one Secure Firewall 1210 running threat defense software at its only office. An outside IT contractor will configure it occasionally from a web browser and does not want to build or license a separate management server. Which management option fits?** Choose one.

- **a.** Secure Firewall device manager running on the firewall
- **b.** Cisco Secure Firewall ASDM connected to the firewall
- **c.** A Firewall Management Center high-availability pair
- **d.** An on-premises Firewall Management Center virtual appliance

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Device manager is the on-box, single-device manager: it is reached from a browser on the firewall itself and needs no separate server.
- **b** ❌ ASDM manages Secure Firewall ASA software, not a firewall running threat defense software.
- **c** ❌ An HA pair is two management servers for large estates; it adds exactly the infrastructure the stem rules out.
- **d** ❌ A management center is a separate multidevice manager the practice would have to deploy, size and license, which the contractor wants to avoid.

**The concept.** Secure Firewall threat defense can be managed locally by the on-box device manager or remotely by a multidevice manager (on-premises or cloud-delivered Firewall Management Center).

**Why this is correct.** With one firewall and no wish to run a management server, the on-box device manager is the fit: it is a web interface hosted on the threat defense device itself. A management center (single or HA pair) is a separate system for managing many devices, and ASDM is the manager for ASA software, not threat defense.

**How to reason it out**

1. Count the devices: one firewall at one site.
2. Note the constraint: no separate management server.
3. Match on-box, browser-based, single-device management to device manager.
4. Rule out ASDM because it manages ASA software, not threat defense.

> **Exam tip:** One threat defense box, no manager server: device manager. Many boxes: a management center.

</details>

📖 Learn this topic: [SCOR 350-701: Firewall Management Options, CIS Hardening, SNMPv3, NETCONF, Secure Syslog and NTP (Topics 2.4, 2.5, 2.7)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-secure-device-management-snmpv3-netconf-cis/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 9

*Network Security*

**A network team is choosing the AAA protocol between 400 Cisco IOS XE routers and Cisco ISE for administrator logins. The security policy requires the whole AAA message body to be encrypted and each CLI command to be approved by the server before it runs. Which protocol and transport meet the policy?** Choose one.

- **a.** TACACS+ over TCP port 49
- **b.** RADIUS over UDP port 1645
- **c.** Kerberos over UDP port 88
- **d.** RADIUS over UDP port 1812

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ TACACS+ encrypts the entire packet body with the shared secret and supports per-command authorization, separate from authentication.
- **b** ❌ 1645 is only the legacy RADIUS authentication port; the protocol still leaves every attribute except the password readable.
- **c** ❌ Kerberos authenticates users with tickets but has no mechanism for a server to authorize each router CLI command.
- **d** ❌ RADIUS hides only the User-Password attribute, and it has no per-command authorization exchange for device administration.

**The concept.** TACACS+ and RADIUS differ in transport, how much of the packet is encrypted and whether authorization is separate from authentication.

**Why this is correct.** TACACS+ runs over TCP 49, encrypts the full packet body (only the header is clear) and separates authentication, authorization and accounting, which allows the server to authorize every command. RADIUS runs over UDP, obfuscates only the password attribute and combines authentication with authorization, so it cannot approve commands one at a time. Kerberos is an authentication protocol only.

**How to reason it out**

1. List the two requirements: full-body encryption and per-command authorization.
2. Recall that RADIUS protects only the User-Password attribute.
3. Recall that only TACACS+ separates authorization so each command can be checked.
4. Choose TACACS+ on TCP 49.

> **Exam tip:** Device administration with per-command control: TACACS+ (TCP 49, full body encrypted). Network access: RADIUS (UDP 1812/1813).

</details>

📖 Learn this topic: [SCOR AAA Troubleshooting: TACACS+ vs RADIUS for Device and Network Access (350-701 2.6)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-aaa-tacacs-plus-radius-troubleshooting/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 10

*Cloud Security*

**A company moves a web application onto Linux virtual machines that it launches from an IaaS provider's console. A vulnerability scan reports missing security updates for the Linux kernel inside those virtual machines. Under the shared responsibility model, who is expected to install the updates?** Choose one.

- **a.** The provider, as the party that runs the hypervisor under the VMs
- **b.** The customer, as the party that runs the guest operating system
- **c.** The provider, as the party that runs the physical servers in the region
- **d.** The image publisher, as the author of the image the VMs started from

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The provider patches the hypervisor and host, not the operating system the customer installed inside the VM.
- **b** ✅ In IaaS the customer controls the guest operating system, so patching the kernel inside the VM is the customer's job.
- **c** ❌ Physical servers and facilities are the provider's, but that layer sits below the guest OS where the missing updates are.
- **d** ❌ A publisher may release newer images, but VMs already running from an image are maintained by the customer who runs them.

**The concept.** In IaaS the provider secures the physical facilities, hosts, network fabric and hypervisor; the customer secures everything from the guest operating system up.

**Why this is correct.** NIST SP 800-145 describes IaaS as giving the consumer control over operating systems, storage and deployed applications. Control and responsibility go together, so the guest OS kernel is the customer's to patch. The hypervisor and physical servers are the provider's, and an image publisher does not maintain VMs that customers already run.

**How to reason it out**

1. Identify the service model: VMs the company launches itself are IaaS.
2. Locate the finding: the kernel inside the VM belongs to the guest OS.
3. Recall that the customer controls and patches the guest OS in IaaS.

> **Exam tip:** IaaS: the provider stops at the hypervisor; the guest OS and up is yours.

</details>

📖 Learn this topic: [SCOR Cloud Security: Shared Responsibility, NIST Cloud Models, Frameworks and CASB (350-701 3.1–3.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cloud-shared-responsibility-nist-models-casb/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 11

*Cloud Security*

**An IaaS customer finds that TCP port 22 on a group of its virtual machines answers connection attempts from any address on the internet. The provider's latest independent audit report shows no exceptions for its data centers, network fabric or hypervisors. Which change is the customer's to make, and closes the exposure?** Choose one.

- **a.** Move SSH on the VMs to TCP 2222 and leave the inbound rule open to any source
- **b.** Enable the provider's DDoS protection plan on the virtual network
- **c.** Restrict the inbound rule that permits TCP 22 from any source address
- **d.** Rotate the SSH host keys and every administrator key pair on the VMs

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Changing the port is a customer change, but any internet host can still reach SSH on the new port; the exposure moves rather than closes.
- **b** ❌ DDoS protection absorbs volumetric attacks but still lets any host complete an SSH connection through the open rule.
- **c** ✅ Virtual network rules such as security groups are customer-configured in IaaS, and narrowing this rule closes the exposure.
- **d** ❌ Key rotation helps if keys leaked, but the service still answers connections from any internet address.

**The concept.** Customer-side network configuration in IaaS: security groups, network ACLs and host firewalls are set by the customer, even though the underlying network fabric is the provider's.

**Why this is correct.** The audit report covers the provider's layers, and they are not the problem. The open port comes from an inbound rule the customer wrote. Narrowing it to known management addresses (or removing direct SSH in favour of a bastion) fixes the exposure. Moving SSH to another port or rotating keys are customer changes that leave the service reachable from anywhere, and DDoS protection addresses volumetric attacks, not who may connect.

**How to reason it out**

1. Separate the provider's audited layers from the tenant's configuration.
2. Find which configuration allows any source on TCP 22.
3. Choose the customer-owned change that removes that path.

> **Exam tip:** A clean provider audit says nothing about your own firewall rules in IaaS.

</details>

📖 Learn this topic: [SCOR Cloud Security: Shared Responsibility, NIST Cloud Models, Frameworks and CASB (350-701 3.1–3.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cloud-shared-responsibility-nist-models-casb/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 12

*Cloud Security*

**A cloud team evaluating Cisco Multicloud Defense asks which part of the solution holds the security policy and which part actually sees the workloads' packets. Which statement describes how the solution divides that work?** Choose one.

- **a.** Policy lives in the Cisco-hosted controller; traffic is backhauled to Cisco's cloud for inspection and returned
- **b.** Policy lives on each gateway's local manager; gateways in the customer's cloud accounts inspect the traffic
- **c.** Policy lives in the cloud provider's firewall console; the gateways stream logs back to the controller
- **d.** Policy lives in the Cisco-hosted controller; gateways in the customer's cloud accounts inspect the traffic

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Multicloud Defense does not backhaul workload traffic to Cisco; inspection happens on gateways inside the customer's cloud accounts.
- **b** ❌ Gateways do not carry their own management plane; policy is defined centrally in the controller and pushed to them.
- **c** ❌ The cloud provider's native firewall rules are not where Multicloud Defense policy is authored, and the gateways inspect traffic inline rather than only logging it.
- **d** ✅ The controller is the SaaS control plane (onboarding, discovery, policy, logging); the gateways are the data plane deployed in the customer's own accounts.

**The concept.** Multicloud Defense separates a SaaS control plane from an in-account data plane.

**Why this is correct.** The Multicloud Defense Controller is Cisco-hosted SaaS: it onboards cloud accounts, discovers assets, orchestrates gateways and holds policy, logging and alerting. The gateways are an auto-scaling fleet the controller deploys into the customer's own AWS, Azure, Google Cloud or OCI accounts, and they inspect ingress, egress and east-west traffic inline. Nothing is backhauled to Cisco, and gateways are not managed one by one.

**How to reason it out**

1. Separate the control plane (policy, orchestration) from the data plane (packet inspection).
2. Place the controller: Cisco-hosted SaaS.
3. Place the gateways: inside the customer's cloud accounts, inline with workload traffic.

> **Exam tip:** Multicloud Defense: controller in Cisco's cloud decides, gateways in your cloud inspect.

</details>

📖 Learn this topic: [SCOR Cloud Network, Application and Data Security: Multicloud Defense, Secure Workload and Splunk Cloud Log Ingestion (350-701 3.4–3.5)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-multicloud-defense-secure-workload-splunk-cloud-logs/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 13

*Secure Service Edge*

**A company runs Catalyst SD-WAN at 40 branches. It now wants cloud-delivered web filtering, SaaS application control and zero trust access to private applications for those branches and for remote staff, bought and managed together with the SD-WAN as one architecture. Which term describes that full combination?** Choose one.

- **a.** Security Service Edge (SSE)
- **b.** Firewall as a Service (FWaaS)
- **c.** Secure Access Service Edge (SASE)
- **d.** Zero Trust Network Access (ZTNA)

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ SSE is the security half only (SWG, CASB, ZTNA, FWaaS); it does not include the SD-WAN networking the company wants in the same architecture.
- **b** ❌ FWaaS is one cloud-delivered security function; it is neither the whole security stack nor the WAN networking.
- **c** ✅ SASE converges WAN networking such as SD-WAN with the cloud-delivered security services, which is exactly the combination described.
- **d** ❌ ZTNA is one SSE component for private application access; it does not cover web filtering, SaaS control or the WAN.

**The concept.** SASE = networking (SD-WAN) + security (SSE) delivered from the cloud; SSE is the security services alone.

**Why this is correct.** The requirement joins two halves: branch WAN networking (the existing SD-WAN) and a set of cloud security services (secure web gateway, CASB, ZTNA). The industry term for that convergence is SASE. SSE was defined later as the security subset without the networking, while ZTNA and FWaaS are individual services inside SSE.

**How to reason it out**

1. List what the company wants: SD-WAN networking plus several cloud security services.
2. Recall that SSE covers only the security services.
3. Recall that SASE adds the WAN networking to SSE.
4. Choose SASE.

> **Exam tip:** SSE is the security stack; SASE is SSE plus SD-WAN networking.

</details>

📖 Learn this topic: [SCOR SSE and SASE: Cisco Secure Access Secure Internet Access (350-701 4.1–4.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-sse-sase-cisco-secure-access-internet-access/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 14

*Secure Service Edge*

**An architect's proposal says: "Buying a Security Service Edge platform will let us retire our MPLS routers, because SSE will choose the best WAN path for each branch application." The security lead says the claim is wrong. Which statement best explains why?** Choose one.

- **a.** SSE still needs a next-generation firewall in each branch to choose the WAN path for inspected traffic
- **b.** SSE protects remote users; branch traffic needs a separate SASE platform before the MPLS routers can go
- **c.** SSE delivers cloud security services; WAN path selection comes from SD-WAN, the networking half of SASE
- **d.** SSE accepts traffic over private circuits, so the MPLS routers stay in place to reach the provider's cloud

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Path selection is an SD-WAN function, not a branch firewall add-on to SSE; SSE inspects traffic in the cloud and chooses no WAN paths.
- **b** ❌ SSE protects branch traffic too (through tunnels from branch devices); the reason the claim fails is that SSE provides no WAN transport or path selection.
- **c** ✅ SSE is the security subset of SASE; path selection and WAN transport belong to SD-WAN, which SASE adds.
- **d** ❌ SSE platforms take traffic over the internet (IPsec tunnels, clients, proxies); private circuits are not required, and this does not address the path-selection claim.

**The concept.** Security Service Edge is the cloud-delivered security part of SASE (SWG, CASB, ZTNA, FWaaS); it does not provide WAN networking.

**Why this is correct.** Gartner's SASE model has two halves: WAN edge networking (SD-WAN, path selection, WAN optimisation) and the security services. SSE names only the security half. A branch that wants to retire MPLS routers needs SD-WAN for transport and path selection; SSE then inspects the traffic that SD-WAN steers to it. The other statements misplace SSE's limits: SSE covers branches as well as remote users, it needs no branch firewall to work, and it is reached over the internet rather than private circuits.

**How to reason it out**

1. Identify the function claimed: WAN path selection.
2. Recall which half of SASE provides it: SD-WAN networking.
3. Recall that SSE is the security half only.
4. Choose the statement that separates the two.

> **Exam tip:** Path selection is SD-WAN; inspection is SSE; together they are SASE.

</details>

📖 Learn this topic: [SCOR SSE and SASE: Cisco Secure Access Secure Internet Access (350-701 4.1–4.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-sse-sase-cisco-secure-access-internet-access/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 15

*Secure Service Edge*

**A company hires an outside audit firm for six weeks. The auditors use their own laptops, on which the company may not install any software, and they need to reach one internal web application in the data center after signing in through the company's identity provider. Which Cisco Secure Access private access method fits?** Choose one.

- **a.** Client-based zero trust access through the Cisco Secure Client ZTA module
- **b.** Browser-based zero trust access through a published application URL
- **c.** A network tunnel group from the audit firm's office edge router
- **d.** Remote access VPN as a service through the Cisco Secure Client VPN module

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Client-based access needs Secure Client (or the ZTA mobile app) installed on the device, which the auditors' laptops may not receive.
- **b** ✅ Browser-based access needs no client: users open the application's public URL, authenticate through SSO and reach only that private web application.
- **c** ❌ A tunnel group connects a whole site, needs the auditors' own network equipment configured and does not follow laptops working elsewhere.
- **d** ❌ VPN as a service also needs the Secure Client VPN module on the device, and it gives routed network access, more than one web application needs.

**The concept.** Browser-based (clientless) zero trust access publishes a private web, SSH or RDP application at a public URL that users reach after SSO, with no software on the device.

**Why this is correct.** The deciding constraint is that nothing may be installed on the auditors' laptops. Client-based zero trust access and VPN as a service both depend on Cisco Secure Client modules, so they are ruled out. Browser-based zero trust access is designed for contractors and partners on unmanaged devices: the administrator enables the browser-based connection method on the private resource and gives it a public URL, and users authenticate through the configured identity provider before reaching only that application. A network tunnel group connects a site, not individual people on their own devices.

**How to reason it out**

1. Note the constraint: no software on the device.
2. Rule out every method that needs a Secure Client module (ZTA and VPN).
3. Rule out site-level connectivity for individual users.
4. Choose browser-based zero trust access.

> **Exam tip:** Unmanaged device, web/SSH/RDP app, no install allowed: browser-based zero trust access.

</details>

📖 Learn this topic: [SCOR Secure Private Access, DLP, AI Guardrails and Investigate (350-701 4.3–4.5)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-secure-private-access-dlp-ai-guardrails-investigate/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 16

*Endpoint Protection and Detection*

**After a ransomware incident, the security team must reconstruct which process launched the encryptor, which files it touched and which hosts it contacted over the previous two weeks. The existing endpoint agent only blocks files that match known malware. Which kind of solution adds that capability?** Choose one.

- **a.** Endpoint Protection Platform (EPP)
- **b.** Mobile Device Management (MDM)
- **c.** Network access posture assessment
- **d.** Endpoint Detection and Response (EDR)

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ An EPP is what they already have: it prevents known or likely-malicious files from running but keeps little history to investigate.
- **b** ❌ MDM enforces configuration, apps and wipe on managed devices; it does not record process activity for investigations.
- **c** ❌ Posture checks whether a device meets policy before or during network access; it does not keep a timeline of process activity.
- **d** ✅ EDR continuously records process, file and network activity on each endpoint, so analysts can rebuild the attack chain after the fact.

**The concept.** EPP is preventive; EDR records endpoint activity so incidents can be detected, investigated and contained.

**Why this is correct.** The requirement is investigation: which process started what, which files changed, which hosts were contacted, over two weeks. That is the continuous telemetry recording at the heart of EDR. EPP blocks threats at or before execution and is already deployed; MDM and posture manage configuration and access, not forensic history.

**How to reason it out**

1. Note the need: a historical timeline of process, file and network activity.
2. Recall that EPP focuses on prevention and keeps little history.
3. Recall that EDR records endpoint telemetry continuously for detection and investigation.
4. Choose EDR.

> **Exam tip:** Prevent = EPP; record, investigate and respond = EDR.

</details>

📖 Learn this topic: [SCOR 350-701: EPP, EDR, MDM, Asset Inventory and Endpoint Posture (Topics 5.1 to 5.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-epp-edr-mdm-asset-inventory-posture/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 17

*Endpoint Protection and Detection*

**A retailer runs 600 self-service kiosks on a locked-down Windows image. It has no security analysts and no plans to hire any. The requirement is to stop known malware and common exploit techniques automatically on the kiosks, with no human needing to review alerts. Which approach fits best?** Choose one.

- **a.** Deploy an EPP with signatures, machine learning and exploit prevention
- **b.** Deploy MDM and push a locked-down kiosk configuration profile to the kiosks
- **c.** Deploy an EDR and have the help desk review its detections at the end of each day
- **d.** Deploy network posture checks and quarantine kiosks that fail them

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ An EPP blocks threats automatically before or at execution, which is exactly what an unstaffed kiosk estate needs.
- **b** ❌ A kiosk profile hardens configuration but does not detect or block malware or exploit attempts.
- **c** ❌ EDR value comes from analysts investigating and responding; the retailer has none, and daily review is not automatic prevention.
- **d** ❌ Posture checks compliance at network access; it does not stop malware from executing on the kiosk.

**The concept.** EPP gives automatic prevention; EDR needs people (or a service) to investigate and respond.

**Why this is correct.** The deciding constraint is "no analysts, no human review". EPP is built to prevent automatically: signature and hash matching, machine-learning file analysis and exploit prevention stop most commodity threats with no one watching. EDR adds detection and investigation that only pays off when someone works the alerts. MDM and posture do not stop malware.

**How to reason it out**

1. Identify the goal: automatic prevention of known malware and exploits.
2. Identify the constraint: nobody will review alerts.
3. Match prevention without analysts to EPP.
4. Reject EDR (needs analysts) and MDM/posture (no malware blocking).

> **Exam tip:** With no one to work alerts, prevention (EPP) does the job; EDR needs an analyst or a managed service behind it.

</details>

📖 Learn this topic: [SCOR 350-701: EPP, EDR, MDM, Asset Inventory and Endpoint Posture (Topics 5.1 to 5.3)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-epp-edr-mdm-asset-inventory-posture/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 18

*Endpoint Protection and Detection*

**A company already uses Cisco Secure Client for remote access VPN. Laptops must keep DNS-layer protection against malicious domains when users work from hotels and the VPN is not connected, and the company does not want to install a second agent. Which Secure Client module meets the requirement?** Choose one.

- **a.** Network Access Manager (NAM)
- **b.** Umbrella Roaming Security
- **c.** ISE Posture compliance
- **d.** Network Visibility Module (NVM)

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ NAM manages 802.1X wired and wireless connections and identity; it provides no protection against malicious domains.
- **b** ✅ This module enforces Umbrella DNS-layer security on the endpoint whenever the VPN is not active, inside the same Secure Client package.
- **c** ❌ ISE Posture checks whether the endpoint meets compliance requirements for network access; it does not filter DNS requests.
- **d** ❌ NVM collects endpoint flow telemetry for analysis; it does not resolve or block malicious domains.

**The concept.** Cisco Secure Client is one agent with optional modules: VPN, Umbrella Roaming Security, ISE Posture, Network Visibility Module, Network Access Manager, Secure Endpoint and cloud management.

**Why this is correct.** The requirement is DNS-layer protection off-network from the agent that is already installed. The Umbrella Roaming Security module provides exactly that and applies when no VPN is active. NVM is telemetry, ISE Posture is compliance assessment and NAM is network access, so none of them blocks malicious domains.

**How to reason it out**

1. Identify the protection asked for: DNS-layer filtering of malicious domains.
2. Note it must work off-network with no VPN and in the existing agent.
3. Match DNS-layer security to the Umbrella Roaming Security module.
4. Rule out telemetry, posture and 802.1X modules.

> **Exam tip:** Off-network DNS-layer protection inside Secure Client is the Umbrella Roaming Security module.

</details>

📖 Learn this topic: [SCOR 350-701: Cisco Secure Endpoint, Secure Client and Malware Analytics (Topics 5.4 to 5.6)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-cisco-secure-endpoint-malware-analytics/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 19

*Network Access, Visibility, and Enforcement*

**A hotel wants visitors in its lobby to reach the internet over Wi-Fi after they accept an acceptable use policy on a web page. Visitors must not create or receive any username or password, and no employee should take part in granting access. Which Cisco ISE portal meets the requirement?** Choose one.

- **a.** A Self-Registered Guest portal that shows the AUP page
- **b.** A BYOD portal that shows the AUP page before onboarding
- **c.** A Hotspot Guest portal that shows only the AUP page
- **d.** A Sponsored-Guest portal that shows the AUP page first

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Self-registration creates guest credentials that the visitor then uses to sign in, which the hotel does not want.
- **b** ❌ The BYOD portal onboards employees' personal devices with their own credentials; it is not for anonymous visitors.
- **c** ✅ A Hotspot Guest portal grants access without credentials; the visitor only accepts the AUP (an optional access code can be added).
- **d** ❌ Sponsored guests sign in with accounts that an employee (sponsor) creates, so staff would take part.

**The concept.** Cisco ISE offers three guest portal types: Hotspot (no credentials), Self-Registered (guests create their own accounts) and Sponsored (an employee creates the accounts).

**Why this is correct.** The deciding requirements are no credentials and no employee involvement. Only the Hotspot Guest portal gives access after an AUP acceptance alone. Self-Registered and Sponsored portals both end with the guest signing in with a username and password, and the Sponsored flow needs a sponsor to create the account.

**How to reason it out**

1. List the constraints: no credentials, no staff involvement.
2. Recall which ISE guest portal works without credentials.
3. Rule out portals that end in a credential sign-in.
4. Choose the Hotspot Guest portal.

> **Exam tip:** No credentials and no sponsor: Hotspot. Guest creates the account: Self-Registered. Employee creates it: Sponsored.

</details>

📖 Learn this topic: [SCOR Cisco ISE Guest Access, Profiling, Posture, BYOD and Device Compliance (350-701 6.1–6.2)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-ise-guest-profiling-posture-byod-compliance/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

## Question 20

*Network Access, Visibility, and Enforcement*

**A company is replacing password-based wired authentication. Each laptop and the Cisco ISE Policy Service nodes must prove their identity with X.509 credentials issued by the company CA, and no user password may be sent during the exchange. Which EAP method meets the requirement?** Choose one.

- **a.** PEAP with ISE presenting its server certificate
- **b.** EAP-TLS with a client certificate on every laptop
- **c.** EAP-FAST with a PAC and an inner MSCHAPv2 login
- **d.** EAP-MD5 with a per-laptop hashed credential

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ PEAP builds a TLS tunnel with only the ISE server certificate; the client then authenticates inside it, usually with an MSCHAPv2 password.
- **b** ✅ EAP-TLS authenticates both sides with certificates: ISE presents its server certificate and the laptop presents its client certificate. No password is involved.
- **c** ❌ EAP-FAST protects the exchange with a PAC, but the inner MSCHAPv2 method sends a password-based credential.
- **d** ❌ EAP-MD5 is a password challenge with no server authentication and no certificates; it cannot meet either requirement.

**The concept.** 802.1X carries an EAP method between the supplicant and ISE. The method decides which side proves its identity and how.

**Why this is correct.** Only EAP-TLS uses certificates on both the client and the server. PEAP and EAP-FAST protect an inner method that is normally password-based (MSCHAPv2), and EAP-MD5 has no server authentication at all.

**How to reason it out**

1. Note the two requirements: certificates on both sides, and no passwords.
2. PEAP and EAP-FAST rely on an inner password method, so they fail the second requirement.
3. EAP-MD5 fails both requirements.
4. EAP-TLS is the only method with mutual certificate authentication.

> **Exam tip:** Mutual certificates, no passwords: EAP-TLS. Server certificate plus inner password: PEAP.

</details>

📖 Learn this topic: [SCOR Cisco ISE 802.1X, MAB and Change of Authorization (CoA) Configuration (350-701 6.3–6.4)](https://www.savemycert.com/revision/cisco-scor-350-701/scor-ise-802-1x-mab-coa-network-access-control/?utm_source=github&utm_medium=readme&utm_campaign=scor-study-guide)

---

[← Back to the SCOR study guide](README.md)
