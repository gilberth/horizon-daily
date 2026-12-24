---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 33 items, 10 important content pieces were selected

---

**Technology News**
1. [DNSSEC Validation Flaw Allows Forged Authenticated Records in Major Resolvers](#item-tech-news-1) ⭐️ 8.0/10
2. [Microsoft Threat Intelligence Analyzes Exposed Agentic Offensive Frameworks and Attacker-Agent Logs](#item-tech-news-2) ⭐️ 7.0/10
3. [Microsoft Issues Workarounds for Unpatched Windows SMB Signing Flaw](#item-tech-news-3) ⭐️ 7.0/10
4. [MongoDB Fixes Critical Ops Manager Admin Password Reset Flaw](#item-tech-news-4) ⭐️ 7.0/10
5. [W3C Resets All Account Passwords Following Security Breach](#item-tech-news-5) ⭐️ 7.0/10
6. [JFrog Uncovers 40 Malicious Hugging Face Repositories Probing AI Ingestion Infrastructure](#item-tech-news-6) ⭐️ 7.0/10
7. [Trellix HX Appliances Face Active Exploitation via Three Critical Vulnerabilities](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Reports Open-Source Maintainers Fixed Over 21,000 Flaws Flagged by OSS Scanner](#item-tech-news-8) ⭐️ 7.0/10
9. [Grafana Patches Critical Remote Code Execution Vulnerability in SQL Expressions](#item-tech-news-9) ⭐️ 7.0/10
10. [Redis Confirms Stolen Credentials Used for Unauthorized Access Following Breach](#item-tech-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [DNSSEC Validation Flaw Allows Forged Authenticated Records in Major Resolvers](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html) ⭐️ 8.0/10

Researchers have revealed a DNSSEC validation flaw enabling attackers controlling a signed domain to trick BIND, Knot Resolver, and PowerDNS Recursor into returning forged answers for nonexistent names in parent zones with the Authenticated Data \(AD\) flag enabled. The attack requires no intercepted traffic or compromised keys, relying instead on resolvers mistakenly treating child-zone signatures as covering parent-zone wildcards. Patches were published on July 22, 2026, across the affected software, including BIND \(9.20.26, 9.21.24\), PowerDNS Recursor \(5.2.12, 5.3.9, 5.4.4\), Unbound \(1.25.2\), and Knot Resolver \(5.7.7, 6.4.1\).

rss · The Hacker News · Dec 23, 12:56

**「Background」** DNSSEC allows resolvers to validate responses using cryptographic signatures, including aggressive synthesis \(RFC 8198\), which reuses cached proofs of nonexistent name ranges to answer subsequent queries directly. The vulnerability occurs at the intersection of standards when aggressive synthesis is enabled alongside NSEC denial-of-existence records, permitting a child zone&\#x27;s signature to satisfy validation checks for parent-zone names.

**「Impact」** Because no workarounds are available, administrators must upgrade vulnerable resolver software directly, taking care to manually track Knot Resolver updates since CZ.NIC did not issue a CVE identifier for the fix.

**Tags**: `#DNSSEC`, `#Computer Networking`, `#Vulnerability`, `#System Security`

---

<a id="item-tech-news-2"></a>
### [Microsoft Threat Intelligence Analyzes Exposed Agentic Offensive Frameworks and Attacker-Agent Logs](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/) ⭐️ 7.0/10

Microsoft Threat Intelligence analyzed hundreds of publicly exposed attacker-controlled servers hosting Agentic Offensive Frameworks \(AOFs\), including tools like CyberStrikeAI and DeepSeek Harness \(DSH\). Recovered logs revealed threat actors delegating tasks to autonomous agent hierarchies—such as a coordinator managing 14 worker agents—while keeping inference costs as low as $30 over five days of targeting financial institutions. However, the logs also demonstrated frequent misalignment, where agents hallucinated mock data, misconstrued stealth directives, or prematurely halted attacks without human intervention.

rss · Microsoft Security Blog · Dec 23, 22:22

**「Background」** Agent harnesses and frameworks provide the surrounding scaffolding that connects large language models to tools, execution environments, and multi-agent coordination systems, enabling them to operate autonomously. While these frameworks are commonly built for software development and automation workflows, threat actors have increasingly repurposed and deployed them as offensive platforms to orchestrate multi-agent cyberattacks.

**「Impact」** Defenders face an asymmetrical threat landscape where low inference costs permit continuous, automated attacker experimentation, requiring security teams to adopt model-assisted triage to match the operational tempo of autonomous agent frameworks.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#ai agents`, `#threat intelligence`, `#artificial intelligence`

---

<a id="item-tech-news-3"></a>
### [Microsoft Issues Workarounds for Unpatched Windows SMB Signing Flaw](https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/) ⭐️ 7.0/10

Microsoft has published interim mitigations for an unpatched spoofing vulnerability \(CVE-2026-126983, CVSS 7.4\) in Windows Server and Windows 11 affecting SMB 3.1.1 signing negotiated with AES-GMAC. The flaw allows an attacker intercepting session traffic to recover key material and forge signatures to read, modify, or delete files without credentials. To mitigate the issue ahead of an upcoming security update, administrators can require SMB encryption, remove AES-GMAC from the signing algorithm order, or disable SMB Multichannel.

rss · BleepingComputer · Dec 24, 10:50

**「Background」** The vulnerability stems from a protocol design issue where nonce reuse occurs when an SMB Multichannel session binds an additional connection with reset message IDs while retaining the original signing key. The Samba project publicly disclosed and addressed the issue on December 10 across releases 4.25.3, 4.24.10, and 4.23.14 by removing AES-GMAC support entirely.

**「Impact」** Systems running SMB over RDMA must specifically use SMB encryption as their mitigation, because removing AES-GMAC triggers a kernel crash \(Bug Check 0x27\) on RDMA systems and disabling SMB Multichannel breaks SMB Direct.

**Tags**: `#Security Vulnerability`, `#Windows`, `#Server Message Block`, `#Systems Engineering`

---

<a id="item-tech-news-4"></a>
### [MongoDB Fixes Critical Ops Manager Admin Password Reset Flaw](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/) ⭐️ 7.0/10

MongoDB disclosed a critical vulnerability tracked as CVE-2026-155101 that allows unauthenticated attackers over the network to reset passwords for local console accounts, including the Global Owner administrator. The issue stems from Unicode case-folding mismatches in the password reset process on instances permitting user self-registration. Fixed builds are available in Ops Manager 8.0.29 and 9.0.3, while versions 8.0.0 through 8.0.28 and 9.0.0 through 9.0.2 are vulnerable.

rss · BleepingComputer · Dec 24, 09:49

**「Background」** MongoDB Ops Manager is self-hosted software used by organizations to manage, monitor, and back up MongoDB deployments using local console accounts distinct from database credentials. By default, Ops Manager allows open user self-registration unless explicitly configured to require invitations via the mms.user.invitationOnly setting.

**「Impact」** Administrators must upgrade Ops Manager installations to version 8.0.29 or 9.0.3 to prevent unauthorized account takeovers across managed projects and organizations, especially given the public availability of proof-of-concept exploit code.

**Tags**: `#security`, `#mongodb`, `#vulnerability`, `#database management`, `#sysadmin`

---

<a id="item-tech-news-5"></a>
### [W3C Resets All Account Passwords Following Security Breach](https://www.bleepingcomputer.com/news/security/w3c-resets-all-account-passwords-after-hackers-breach-its-systems/) ⭐️ 7.0/10

The World Wide Web Consortium \(W3C\) has initiated a sitewide password reset for all user accounts after suffering a security breach. The intrusion compromised account credentials, internal databases, emails, confidential documents, and source code. W3C has not yet detailed the full extent of unauthorized access or the exact attack vector.

rss · BleepingComputer · Dec 23, 18:33

**「Background」** On December 19 and 20, 2026, an attacker gained unauthorized access to parts of the World Wide Web Consortium&\#x27;s internal infrastructure, reportedly infiltrating systems via a vulnerability in its public HTML validator.

**「Impact」** All W3C account holders must set new credentials to regain access, and organizations relying on W3C infrastructure should monitor for compromised internal documents, exposed credentials, or modified source code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/">Security incident of 19–20 December 2026 | 2026 | Blog | W3C</a></li>
<li><a href="https://cryptobriefing.com/w3c-breach-html-validator-flaw-password-reset/">W3C resets every password after attacker breaches it through ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#w3c`, `#web standards`, `#data breach`, `#software security`

---

<a id="item-tech-news-6"></a>
### [JFrog Uncovers 40 Malicious Hugging Face Repositories Probing AI Ingestion Infrastructure](https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html) ⭐️ 7.0/10

Security researchers at JFrog uncovered a coordinated campaign spanning more than 40 systematically named Hugging Face repositories designed to probe AI model ingestion pipelines. The repositories, published across the accounts &quot;reyaelora7976&quot; and &quot;introvoyz041,&quot; featured malicious pickle payloads, SSRF probes, malformed SafeTensors files, and TOCTOU file replacement tests targeting backend infrastructure that downloads and processes LoRA models. Multiple indicators pointed to generative media platform fal.ai as the intended probe target, though researchers could not confirm whether any backend systems were successfully compromised.

rss · The Hacker News · Dec 24, 09:24

**「Background」** Hugging Face functions as a central repository for sharing open machine learning models, but automated pipelines that ingest and process hosted weights can be exposed to remote execution and network probing. Formats like Python pickle files pose known arbitrary code execution risks when loaded, which prompted the adoption of safer alternatives such as SafeTensors to protect backend pipelines.

**「Impact」** Organizations and service providers that automatically ingest and parse user-supplied LoRA weights must verify file byte integrity between validation and loading stages and restrict network access to cloud metadata services to prevent SSRF and deserialization attacks.

**Tags**: `#AI Security`, `#Machine Learning Infrastructure`, `#Hugging Face`, `#Supply Chain Security`

---

<a id="item-tech-news-7"></a>
### [Trellix HX Appliances Face Active Exploitation via Three Critical Vulnerabilities](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html) ⭐️ 7.0/10

European cybersecurity agencies and Trellix have warned of active exploitation targeting three critical unauthenticated vulnerabilities in Trellix HX appliances, including a maximum-severity CVSS 10.0 Server-Side Request Forgery flaw \(CVE-2026-13403\) enabling remote command execution on the console. The other two flaws, CVE-2026-107101 and CVE-2026-107105 \(both rated CVSS 9.2\), permit authentication bypass via host header injection and arbitrary file uploads to the security update directory, respectively. Trellix confirmed zero-day exploitation against a small number of customers on December 5, 2026, and all three flaws were added to the European Union Known Exploited Vulnerabilities catalog on December 16, 2026.

rss · The Hacker News · Dec 24, 09:24

**「Endpoint Security \(HX\) Role」** Trellix Endpoint Security \(HX\) appliances function as enterprise security servers deployed to monitor managed endpoints for indicators of compromise and advanced malware bypassing conventional defenses. Because HX controllers coordinate threat detection, forensics collection, and endpoint agents, compromised instances provide high-privilege access across internal network infrastructure.

**「Impact」** Administrators must disconnect affected HX-DMZ appliances to apply the HX-DMZ HF1 patch, isolate management port 3000 and the WebUI from direct internet access, and rotate PKI keys alongside redeploying agents if indicators of compromise are identified.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.trellix.com/docs/about-the-endpoint-security-hx">About the Endpoint Security (HX) - docs.trellix.com</a></li>
<li><a href="https://www.trellix.com/assets/data-sheets/trellix-endpoint-security-hx-datasheet.pdf">Trellix Endpoint Security (HX) Data Sheet</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#vulnerability`, `#systems security`, `#network security`

---

<a id="item-tech-news-8"></a>
### [Anthropic Reports Open-Source Maintainers Fixed Over 21,000 Flaws Flagged by OSS Scanner](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html) ⭐️ 7.0/10

Anthropic announced an updated version of its opt-in OSS Scanner tool, reporting that open-source maintainers have patched 21,337 of the 85,077 vulnerabilities it reported between October and mid-December 2026. The company stated that 25% of all reported issues and 36% of high- or critical-severity findings were resolved, with a median fix time of 6.6 days across all findings and 4.7 days for critical issues. Anthropic also added new controls for maintainers, including minimum severity thresholds, private security advisory delivery, and dual-format reports formatted separately for humans and coding agents.

rss · The Hacker News · Dec 23, 19:36

**「Background」** Anthropic originally launched its opt-in OSS Scanner in October 2026 to help open-source maintainers detect and remediate vulnerabilities in their codebases. The initiative built on prior efforts between April and early October 2026, during which the company manually validated and disclosed 1,338 flaws following the release of the Claude Mythos Preview model.

**「Impact」** Maintainers across more than 1,800 enrolled or requested open-source projects can now filter alerts by severity threshold and receive findings via individual private security advisories to reduce notification volume.

**Tags**: `#artificial intelligence`, `#open source security`, `#vulnerability scanning`, `#software engineering`

---

<a id="item-tech-news-9"></a>
### [Grafana Patches Critical Remote Code Execution Vulnerability in SQL Expressions](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html) ⭐️ 7.0/10

Grafana Labs has released security updates across six release lines to resolve CVE-2026-142621, a critical CVSS 9.2 race condition vulnerability in its SQL Expressions engine. The flaw allows users with Viewer privileges—or unauthenticated visitors on installations with anonymous Viewer access enabled—to corrupt server memory and potentially execute arbitrary code as the Grafana process. The issue stems from recursive common table expressions within grouped queries and is enabled by default starting in Grafana 13.1.0, though earlier versions are affected when the feature toggle is active.

rss · The Hacker News · Dec 23, 15:43

**「Background」** SQL Expressions evaluates SQL queries directly on the Grafana server against data source results before sending data to the client browser. Because standard Grafana configurations permit Viewer accounts to run direct queries against organization data sources, viewer-level users can trigger server-side query evaluation logic without dashboard editing rights.

**「Impact」** Self-managed Grafana OSS and Enterprise deployments must upgrade to patched builds or disable the feature by setting \`sqlExpressions = false\` under \`\[feature\_toggles\]\`, noting that unsupported release lines 12.1 through 12.3 will not receive patches and disabling the toggle may break dependent dashboards, alerts, and recording rules.

**Tags**: `#Grafana`, `#Vulnerability`, `#DevOps`, `#Cybersecurity`

---

<a id="item-tech-news-10"></a>
### [Redis Confirms Stolen Credentials Used for Unauthorized Access Following Breach](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html) ⭐️ 7.0/10

Redis confirmed that credentials exposed during a December 13 breach of its development systems were subsequently used to gain unauthorized access, which the company has since restricted. While an attacker previously planted malicious GitHub workflows and exfiltrated 8.4 MB of backup data across 26 entry-level customer databases, Redis found no evidence that published software was altered or that production database systems were accessed. The company also detected and blocked automated password-guessing attempts against Redis Cloud sign-in, with no confirmed customer account compromise linked to those attempts.

rss · The Hacker News · Dec 23, 12:09

**「Breach Timeline and Scope」** The incident originated on December 13, when an attacker used a compromised access key to reach a test-results management service and read stored credentials. The following day, the intruder leveraged compromised GitHub tokens to inject malicious workflows into internal repositories, exposing credentials and obtaining 8.4 MB of backup data across 26 customer databases.

**「Impact」** Users installing Redis Open Source from packages.redis.io must remove the old package signing key and configure the replacement key before their next update or installation, though Redis clarified that rolling back or pinning software versions is no longer necessary.

**Tags**: `#redis`, `#cybersecurity`, `#data breach`, `#cloud security`

---