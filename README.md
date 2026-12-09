# 🛡️ Sandia Training | Presentation Speaker Cheat Sheet

> **Purpose:** Easy-to-scan speaking points for the 7-slide presentation.  
> **Color key:** 🟦 **SAY** = speak aloud · 🟩 **EXPLAIN** = add depth · 🟧 **EXAMPLE** = make it practical · 🟥 **Q&A** = prepare for questions · 🟪 **IISc** = application to our work.

---

## SLIDE 1 | Protecting Emerging Technology Data

### 🟦 SAY
- **Opening:** “Good morning. I will share the key learnings from the three-day cybersecurity training at Sandia National Laboratories.”
- **Focus:** Protecting **emerging technologies** from **advanced cyber threats**, especially **state-sponsored espionage**.
- **Why important:** AI, biotechnology, aerospace, semiconductors, quantum computing, and smart manufacturing hold valuable **research data, designs, source code, and intellectual property**.
- **Three goals:** **Understand threats** → **Build threat-hunting and incident-response skills** → **Learn from peers**.

### 🟩 EXPLAIN
- **Emerging technologies:** New or rapidly developing technologies with significant potential applications.
- **Dual-use:** Technology with both **civilian and military** applications.
- **Cyber espionage:** Secretly obtaining confidential information through cyber operations, often without obvious disruption.

### 🟧 EXAMPLE
- **AI:** Model weights, training data, and algorithms.
- **Biotech:** Genomic and drug-development research.
- **Semiconductors:** Chip designs and manufacturing recipes.
- **Aerospace:** Engineering and propulsion designs.
- **Quantum:** Algorithms and experimental research.
- **Smart manufacturing:** Production systems and industrial processes.

### 🟥 IF ASKED
- **Why research institutions?** Valuable unpublished work, specialized equipment, research partnerships, and intellectual property.
- **Why state-sponsored threats?** They may have substantial resources, long-term objectives, and patience to remain undetected.
- **What is dual-use?** For example, a drone may support agriculture or military reconnaissance.

**➡️ Transition:** “With that context, Day 1 focused on who attacks these environments and how.”

---

## SLIDE 2 | Day 1: Understanding the Threats

### 🟦 SAY
- **Threat actors:** State-linked groups associated with **China, Russia, North Korea, and Iran**, alongside criminals and insiders.
- **What they want:** **Design files, source code, test data, credentials, and signing keys**.
- **How they operate:** **Initial access → Persistence → Privilege escalation → Lateral movement → Data exfiltration**.
- **Key lesson:** Attackers often use **valid accounts and legitimate administration tools**, not only malware.

### 🟩 EXPLAIN THE ATTACK STAGES
1. **Initial access:** First entry, e.g., phishing, exposed service, vulnerable application, or stolen password.
2. **Persistence:** A way to return later, e.g., scheduled task, service, web shell, or compromised account.
3. **Privilege escalation:** Gaining more powerful permissions, e.g., administrator rights.
4. **Lateral movement:** Moving from one machine to another using accounts or remote-management tools.
5. **Exfiltration:** Moving sensitive data outside the organization, possibly through encrypted traffic.

### 🟧 EXAMPLE
- An attacker exploits a vulnerable web server → places a **web shell** → steals credentials → accesses a file server → compresses and transfers research files.

### 🟥 IF ASKED
- **APT vs malware?** **APT** refers to a sustained, targeted threat actor or campaign; **malware** is malicious software that an APT may use.
- **Web shell?** A malicious server-side component that lets an attacker perform unauthorized actions through web requests.
- **Backdoor?** A hidden or unauthorized access mechanism.
- **Signing key?** A cryptographic private key used to sign software; theft may allow malicious code to appear signed by a trusted publisher.
- **C2?** **Command and control**, the communication channel used to direct compromised systems.

**➡️ Transition:** “Next, I will briefly explain some of the APT groups associated with these campaigns.”

---

## SLIDE 3 | Who Is Targeting This Data?

### 🟦 SAY
- **APT = Advanced Persistent Threat:** A capable, targeted adversary or sustained intrusion campaign.
- **APT10 (China-linked):** Known for compromising **IT service providers** to reach customers.
- **APT40 (China-linked):** Associated with targeting **research and engineering information**, including exposed internet-facing systems.
- **APT41 (China-linked):** Associated with **espionage and financially motivated operations**.
- **APT29 (Russia-linked):** Associated with **cyber espionage and supply-chain compromise**.
- **Main point:** A trusted vendor, account, or update channel can become an attack path.

### 🟩 EXPLAIN
- **MSP:** **Managed Service Provider**, a company that manages IT services for other organizations.
- **Supply-chain attack:** Compromising a trusted supplier, software distribution process, or service relationship to reach downstream targets.
- **Attribution:** Linking an intrusion to a group by combining **malware, infrastructure, tactics, targeting, and historical intelligence**. It is not always certain.

### 🟧 EXAMPLE
- A provider manages 20 customers. If its privileged access is compromised, several customer environments may be exposed.
- **SolarWinds** illustrates how trusted software supply chains can be abused.

### 🟥 IF ASKED
- **APT10 vs APT40?** Both have been publicly linked to Chinese espionage, but their reported campaigns and targeting histories differ.
- **How do we identify an APT?** Correlate multiple independent indicators; **one IP address or technique alone is not proof**.
- **Why target vendors?** They often have trusted access to multiple organizations.

> **Accuracy note:** APT10, APT29, and SolarWinds are **supplementary examples from public reporting**, not topics identified as part of the original course summary.

**➡️ Transition:** “These are not just theoretical risks. The next slide covers actual campaigns.”

---

## SLIDE 4 | Real-World Case Studies

### CASE 1 | Operation CuckooBees

#### 🟦 SAY
- A long-running **cyber-espionage campaign** involving theft of **R&D and manufacturing information**.
- Reported techniques included **web shells, stolen credentials, remote administration, scheduled tasks, and concealed data collection**.
- **Lesson:** Attackers may remain hidden for a long time and use ordinary system features to maintain access.

#### 🟩 EXPLAIN
- **Scheduled task:** Windows feature that runs a command or program automatically at a chosen time or trigger.
- **Persistence check:** Review newly created tasks, executable paths, user accounts, parent processes, and task creation events.
- **Suspicious archive:** Unexpected compressed files or renamed archiving utilities can merit investigation, but are not proof on their own.

#### 🟥 IF ASKED
- **How to detect it?** Correlate endpoint events, task changes, unusual logins, suspicious file access, and outbound traffic.
- **Why difficult?** Legitimate tools and valid credentials can blend into routine activity.

### CASE 2 | Taiwan Semiconductor Attacks

#### 🟦 SAY
- Attackers reportedly used **fake job applications** sent through **compromised university email accounts**.
- Campaign reporting described **Cobalt Strike** and a **custom backdoor**.
- **Lesson:** Even a familiar sender address does not guarantee a safe attachment.

#### 🟩 EXPLAIN
- **Cobalt Strike:** A legitimate adversary-simulation platform that has also been abused by attackers.
- **Backdoor:** Unauthorized access capability that can let attackers return.

#### 🟥 IF ASKED
- **Is Cobalt Strike malware?** Not inherently; it is a legitimate tool that can be misused.
- **How to defend?** Attachment inspection, endpoint detection, MFA, account monitoring, and user reporting.

### CASE 3 | Operation Cloud Hopper

#### 🟦 SAY
- Attackers targeted **managed service providers** to gain access to their **customers**.
- **Lesson:** Third-party access is a major security boundary.

#### 🟩 EXPLAIN
- Reduce risk with **least privilege, MFA, vendor access reviews, monitoring, and separate admin accounts**.

> **Accuracy note:** Cloud Hopper was added as a supplementary case from public reporting.

**➡️ Transition:** “After studying these attacks, Days 2 and 3 focused on investigating suspicious activity hands-on.”

---

## SLIDE 5 | Days 2–3: Hands-On Threat Hunting

### 🟦 SAY
- **Day 2:** Windows host and memory forensics, suspicious processes, network connections, DLL activity, registry entries, services, scheduled tasks, WMI, and Sysmon logs.
- **Day 3:** Continue the simulated investigation, build an **attacker timeline**, record **hashes and evidence**, and present findings clearly to leadership.
- **Key learning:** Preserve evidence, understand normal system behavior, correlate artifacts, and document every action.

### 🟩 EXPLAIN THE MAIN CONCEPTS
- **Threat hunting:** Proactively looking for suspicious behavior, even when no alert has fired.
- **Digital forensics:** Identifying, preserving, analyzing, and documenting digital evidence.
- **RAM / memory analysis:** Investigating volatile evidence such as active processes, connections, and loaded modules.
- **Why memory first?** It may disappear or change when a machine is shut down; collection order still depends on safety and incident needs.
- **Process masquerading:** A malicious process imitates a trusted name, e.g., `scvhost.exe` instead of `svchost.exe`.
- **DLL injection:** Causing code to load into another process; may be legitimate or malicious depending on context.
- **WMI:** Windows Management Instrumentation, used for administration but also potentially abused for execution and persistence.
- **Persistence locations:** Registry autoruns, services, scheduled tasks, and WMI event subscriptions.

### 🟧 PRACTICAL INVESTIGATION EXAMPLE
1. **Alert / hypothesis:** Unusual PowerShell activity on a Windows endpoint.
2. **Preserve evidence:** Record host, time, account, alerts; acquire volatile evidence if appropriate.
3. **Check process tree:** Which parent launched PowerShell? What command line ran?
4. **Check persistence:** New scheduled task, service, or registry autorun?
5. **Check network:** DNS queries, destination IPs, repeated outbound connections?
6. **Scope:** Are other endpoints showing the same behavior?
7. **Timeline:** Combine timestamps from Sysmon, Windows logs, EDR, and network evidence.
8. **Respond:** Contain as authorized, remediate root cause, validate, and document.

### 🟩 SYSMON EVENTS TO REMEMBER
- **Event ID 1:** Process creation.
- **Event ID 3:** Network connection.
- **Event ID 7:** Image / DLL load.
- **Event ID 8:** CreateRemoteThread.
- **Event ID 11:** File creation.
- **Event IDs 12–14:** Registry activity.
- **Event ID 22:** DNS query.

> Event availability depends on the **Sysmon configuration**.

### 🟥 IF ASKED
- **Threat hunting vs incident response?** Hunting proactively seeks threats; incident response investigates and manages suspected or confirmed incidents.
- **Why inspect process paths?** Malware can copy trusted names; location, signature, command line, and parent process provide context.
- **What is a hash?** A digest used to identify or compare file contents; a hash match alone must be interpreted carefully.
- **What is chain of custody?** A documented record of who collected, handled, transferred, and accessed evidence.

**➡️ Transition:** “The exercises led to four practical lessons we can apply to our own environment.”

---

## SLIDE 6 | Key Takeaways for Our Team

### 🟦 SAY
1. **Attackers blend in:** They may use valid passwords and legitimate Windows tools. We need good logs and a baseline of normal activity.
2. **One foothold is not the whole incident:** Removing one file or task may leave other persistence mechanisms behind.
3. **Memory matters:** Some suspicious execution artifacts exist mainly in RAM.
4. **Documentation matters:** Clear timelines and evidence make response and management reporting more effective.

### 🟪 APPLY AT IISc
- **Endpoint visibility:** Use available Microsoft Defender for Endpoint capabilities and appropriate logging.
- **Identity security:** Review privileged access, MFA, and suspicious sign-ins.
- **Network monitoring:** Correlate firewall, DNS, proxy, and other available telemetry.
- **Vulnerability management:** Prioritize exposed services and track remediation and re-audits.
- **Incident response:** Standardize evidence collection, timelines, containment decisions, and post-incident validation.

### 🟥 IF ASKED
- **Is antivirus enough?** **No.** Use layered defenses: EDR, identity controls, patching, monitoring, and response.
- **How do we know remediation worked?** Confirm access paths are closed, persistence removed, credentials secured, affected systems scoped, and monitoring shows no recurrence.
- **What should we implement first?** Assess existing telemetry and coverage, identify gaps, then prioritize high-value detections and response procedures.

**➡️ Transition:** “Finally, these are the tools discussed during the training and where each fits.”

---

## SLIDE 7 | Toolkit: What It Is, Why It Matters, When to Use It

### 🟦 SAY
- “The tools serve different purposes: **log search, network investigation, endpoint artifact collection, memory acquisition, and host telemetry**. Together they support a more complete investigation.”

### 🟩 TOOL-BY-TOOL SPEAKING POINTS

#### 1. **Elasticsearch + Kibana** | Logs and search
- **What:** Elasticsearch indexes and searches data; Kibana explores and visualizes it.
- **Use when:** Investigating failed logins, process events, suspicious source IPs, and event timelines.
- **Q: Is Kibana a SIEM?** Kibana is an interface; **Elastic Security** provides SIEM-oriented detection and investigation features.

#### 2. **Malcolm** | Network traffic analysis
- **What:** A platform that brings together network traffic and related analysis tools.
- **Use when:** Reviewing unusual outbound traffic, connection patterns, and available packet data.
- **Q: Can it prove exfiltration?** Not always; encryption and limited visibility may prevent confirmation.

#### 3. **Arkime** | Packet and session investigation
- **What:** Captures, indexes, and helps analysts search network traffic sessions.
- **Use when:** Investigating who communicated with whom, when, and over which protocols.
- **Q: Malcolm vs Arkime?** Malcolm is a broader platform; Arkime can be one of its components.

#### 4. **CyberChef** | Data decoding and transformation
- **What:** An analyst utility for Base64, hexadecimal, URL decoding, hashing, and other operations.
- **Use when:** Decoding suspicious strings in logs or network artifacts.
- **Example:** `SGVsbG8=` → **Hello**.
- **Q: Is Base64 encryption?** **No**, it is encoding, not confidentiality protection.

#### 5. **Velociraptor** | Remote endpoint forensics
- **What:** Queries endpoints and collects forensic artifacts across managed machines.
- **Use when:** Checking multiple systems for a suspicious file, registry entry, or other artifact.
- **Q: Velociraptor vs EDR?** Velociraptor emphasizes forensic querying and collection; EDR emphasizes continuous detection and response, with some overlap.

#### 6. **KAPE** | Fast forensic artifact collection
- **What:** Kroll Artifact Parser and Extractor; collects and processes selected Windows artifacts.
- **Use when:** Quickly gathering event logs, registry hives, Prefetch, and related evidence.
- **Q: Why not copy the entire disk?** Targeted triage is faster, although a full forensic image may still be necessary.

#### 7. **Winpmem** | RAM acquisition
- **What:** Captures Windows physical memory for forensic analysis.
- **Use when:** Preserving volatile evidence during an authorized investigation.
- **Q: Winpmem vs Volatility?** **Winpmem acquires** memory; **Volatility analyzes** memory images.

#### 8. **Sysmon** | Windows event telemetry
- **What:** Records detailed system events such as process creation, connections, and selected registry activity.
- **Use when:** Reconstructing process execution and correlating suspicious behavior.
- **Q: Does Sysmon block malware?** **No**, it records events; other controls provide alerting and prevention.

### 🟥 QUICK TOOL COMPARISON
- **Need to search logs?** → **Elastic / Kibana**.
- **Need to inspect network traffic?** → **Malcolm / Arkime**.
- **Need to decode suspicious data?** → **CyberChef**.
- **Need remote endpoint evidence?** → **Velociraptor**.
- **Need rapid Windows artifact collection?** → **KAPE**.
- **Need a RAM image?** → **Winpmem**.
- **Need detailed Windows activity records?** → **Sysmon**.

---

## 🟥 RAPID-FIRE QUESTIONS: ONE-LINE ANSWERS

- **APT:** Advanced Persistent Threat, a sustained targeted adversary or campaign.
- **IOC:** Indicator of Compromise, e.g., suspicious hash, domain, or IP.
- **TTP:** Tactics, Techniques, and Procedures describing adversary behavior.
- **MITRE ATT&CK:** A knowledge base of observed adversary tactics and techniques.
- **Persistence:** Maintaining access after initial compromise.
- **Privilege escalation:** Obtaining higher permissions.
- **Lateral movement:** Moving between systems in an environment.
- **C2:** Command-and-control communication with compromised systems.
- **Exfiltration:** Unauthorized transfer of data.
- **Web shell:** Malicious server-side component enabling remote actions.
- **Backdoor:** Unauthorized method of retaining access.
- **Supply-chain attack:** Compromising a trusted supplier or dependency to reach a target.
- **Threat hunting:** Proactive search for hidden malicious activity.
- **Digital forensics:** Preservation and analysis of digital evidence.
- **Chain of custody:** Documented history of evidence handling.
- **Memory acquisition:** Capturing RAM contents.
- **Memory analysis:** Examining a memory image for artifacts.

---

## 🎤 CLOSING SCRIPT | 30–45 Seconds

> “To summarize, this three-day training showed how advanced threat actors target research and emerging technologies, and how defenders can investigate their activity. We studied real-world espionage cases, practiced Windows and memory forensics, and learned how to build evidence-based incident timelines. My biggest takeaway is that prevention alone is not enough. We need **good visibility, proactive hunting, careful evidence collection, and structured response**. These are valuable lessons for strengthening security monitoring and incident readiness at IISc. Thank you. I’m happy to take questions.”

---

## ✅ FINAL PRESENTATION REMINDERS

- **Speak in this order:** **What it is → How it works → Example → Why it matters**.
- **Pause after each key term**; explain acronyms before using them repeatedly.
- **Do not overclaim:** Distinguish **course content**, **supplementary public case studies**, **hands-on activities**, and **future recommendations**.
- **If unsure of a technical detail:** Say, “I would verify that against the incident evidence or official documentation before drawing a conclusion.”
- **Main message:** **Visibility + detection + evidence + response**.
