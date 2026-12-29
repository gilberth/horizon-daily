---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 30 items, 10 important content pieces were selected

---

**Technology News**
1. [Critical Unpatched Flaws in ByteDance UI-TARS npm Packages Face Active Exploitation](#item-tech-news-1) ⭐️ 8.0/10
2. [Citrix Endpoint Management Cloud Breached, Prompting Widespread Credential Rotation](#item-tech-news-2) ⭐️ 7.0/10
3. [Mistral AI Discloses Security Breach Involving Vibe Sandboxes](#item-tech-news-3) ⭐️ 7.0/10
4. [Halo Patches Exploited Zero-Day Halo2Shell Vulnerability on Self-Hosted HaloPSA Servers](#item-tech-news-4) ⭐️ 7.0/10
5. [PaperCut Patches NG and MF Software Following Exploitation by Chained Vulnerabilities](#item-tech-news-5) ⭐️ 7.0/10
6. [Ansible Galaxy Taken Offline After Zero-Day Breach Targets GitHub OAuth Tokens](#item-tech-news-6) ⭐️ 7.0/10
7. [mailcow Patches SOGo Flaw Allowing Unauthenticated Access to All Server Mailboxes](#item-tech-news-7) ⭐️ 7.0/10
8. [Attackers Exploit LiteLLM Deployments to Steal AI Credentials and Mint Virtual Keys](#item-tech-news-8) ⭐️ 7.0/10
9. [Nine Backdoored AdalFlow Releases on PyPI Deploy Persistent Credential Stealer](#item-tech-news-9) ⭐️ 7.0/10
10. [Google Restricts Gemini Models from Cracking Cryptographic Schemes](#item-tech-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Critical Unpatched Flaws in ByteDance UI-TARS npm Packages Face Active Exploitation](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) ⭐️ 8.0/10

A maximum-severity vulnerability tracked as CVE-2026-81735 \(CVSS 10.0\) in ByteDance&\#x27;s UI-TARS AI agent desktop project is being actively exploited in the wild, VulnCheck confirmed. Although ByteDance merged a fix into GitHub, it was never published to npm packages mcp-http-server \(v1.2.4\), @agent-infra/mcp-server-commands \(v1.2.29\), and @agent-infra/mcp-server-filesystem \(v1.2.29\) before the repository was archived on November 9, 2026. The flaw allows remote command execution because the Model Context Protocol \(MCP\) servers listen on all network interfaces without authentication. Additionally, researchers identified an unpatched DNS rebinding flaw \(GHSA-h392-jwjc-v348, CVSS 9.6\) enabling browser-based attacks against localhost instances.

rss · The Hacker News · Dec 29, 07:50

**「Background」** Model Context Protocol \(MCP\) servers expose operational capabilities, such as running local commands or accessing the filesystem, to AI agents over HTTP or stdio interfaces. Security firm Pluto Security discovered the UI-TARS vulnerabilities in June 2026, finding that the project&\#x27;s HTTP servers omitted authentication and did not enable DNS rebinding protections available in the underlying MCP TypeScript SDK.

**「Impact」** Users running affected npm distributions risk complete system compromise through unauthorized remote execution; administrators should remove the archived packages, inspect environments for unauthorized child processes, and explicitly bind services to localhost with strict host validation.

**Tags**: `#Security`, `#AI Agents`, `#Vulnerabilities`, `#Model Context Protocol`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Citrix Endpoint Management Cloud Breached, Prompting Widespread Credential Rotation](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/) ⭐️ 7.0/10

Citrix warned that an attacker breached its Endpoint Management cloud service on December 24, 2026, stealing customer databases, backups, and sensitive secrets. Although the intrusion directly affected a subset of tenants, Citrix is advising all cloud customers to rotate all configured secrets, including Active Directory and Microsoft Entra ID credentials, Wi-Fi and VPN passwords, and Apple device management tokens. While Citrix rebuilt and patched the cloud environment and replaced its own keys, customer-configured secrets must be remediated manually by administrators.

rss · BleepingComputer · Dec 29, 08:14

**「Background」** The intrusion stemmed from CVE-2026-90436, a critical 9.8-rated flaw in the deprecated Apache Axis 1.4 library that allows unauthenticated remote code execution. The vulnerability was publicly disclosed in November 2026 without an upstream patch for the end-of-life 1.x branch and was subsequently added to CISA&\#x27;s Known Exploited Vulnerabilities catalog. The same flaw has also been observed targeting on-premises XenMobile Server installations across the 10.15 and 10.16 branches.

**「Impact」** Administrators must rotate all directory bind passwords, policy-distributed Wi-Fi and VPN credentials, and Apple APNs certificates, ensuring APNs renewals maintain identical Apple IDs to avoid requiring fleet-wide device re-enrollment.

**Tags**: `#cybersecurity`, `#data breach`, `#citrix`, `#cloud security`, `#enterprise software`

---

<a id="item-tech-news-3"></a>
### [Mistral AI Discloses Security Breach Involving Vibe Sandboxes](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/) ⭐️ 7.0/10

Mistral AI has notified customers of a security breach after unauthorized attackers accessed user Vibe sandboxes in early November. The Paris-based artificial intelligence company is advising impacted users to immediately rotate their credentials. Specific details regarding the full extent of the intrusion and affected accounts were not fully detailed in initial notices.

rss · BleepingComputer · Dec 28, 15:45

**「Background」** Mistral AI provides developer platforms and sandboxed execution environments, such as Vibe, designed to isolate code testing and model deployment workflows. Compromises in isolated sandbox environments expose API keys, credentials, and codebases configured within those instances to unauthorized third parties.

**「Impact」** Affected customers using Mistral AI&\#x27;s Vibe sandboxes must immediately rotate associated access credentials and review environments for unauthorized activity to prevent potential account compromise.

**Tags**: `#security breach`, `#Mistral AI`, `#cybersecurity`, `#artificial intelligence`, `#credential management`

---

<a id="item-tech-news-4"></a>
### [Halo Patches Exploited Zero-Day Halo2Shell Vulnerability on Self-Hosted HaloPSA Servers](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html) ⭐️ 7.0/10

Halo has disclosed active exploitation of a zero-day flaw dubbed Halo2Shell that enables unauthenticated attackers to acquire administrator API keys, reset administrator passwords, and execute arbitrary commands elevated to SYSTEM privileges on Windows-based HaloPSA servers. Halo shut down and patched all vendor-hosted instances, while confirming in-the-wild exploitation against unpatched self-hosted servers, with cybersecurity firm Huntress identifying at least one impacted customer. Halo has released fixed versions 2.250.115 for the stable channel and 2.264.9 for beta, alongside indicators of compromise across IIS logs, files, database records, and network processes.

rss · The Hacker News · Dec 29, 04:18

**「Technical Background」** Independent security researcher Sean Bales publicly released details and a proof-of-concept exploit demonstrating that an unauthenticated remote attacker could compromise HaloPSA and escalate privileges to SYSTEM via SeImpersonate and the McpManagementService COM object reference. HaloPSA is a professional services automation platform commonly deployed by managed service providers to manage customer infrastructure, ticketing, and administrative workflows.

**「Mitigation and Incident Response Requirements」** Administrators managing self-hosted HaloPSA deployments must update to version 2.250.115 or 2.264.9, audit systems for indicators of compromise such as newly generated API keys or altered administrative credentials, and ensure that Halo&\#x27;s SQL Server account lacks the sysadmin role with xp\_cmdshell disabled.

**Tags**: `#cybersecurity`, `#vulnerability`, `#zero-day`, `#system administration`

---

<a id="item-tech-news-5"></a>
### [PaperCut Patches NG and MF Software Following Exploitation by Chained Vulnerabilities](https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html) ⭐️ 7.0/10

PaperCut has released security updates 26.0.8 and 25.0.15 for its NG and MF print management software on Windows, Linux, and macOS to address seven vulnerabilities, two of which are rated critical under CVSS 4.0 at 9.2. The vendor confirmed that targeted attacks chained up to four flaws to achieve remote code execution on internet-facing servers, though it has not determined the exact combination of vulnerabilities used. The critical issues include Java deserialization in MF device integrations \(CVE-2026-160619\) and administrative privilege escalation via username normalization \(CVE-2026-160620\). PaperCut described the activity as complex AI-assisted multi-step attacks based on briefings from Anthropic&\#x27;s security research lab, though no public evidence details specific models or the extent of automation.

rss · The Hacker News · Dec 29, 03:36

**「Advance Warning of AI Exploitation」** Horizon&\#x27;s December 25 digest reported that PaperCut had warned administrators of active, multi-step, AI-generated exploit chains targeting internet-facing NG and MF servers ahead of planned patches for versions 26.0.8 and 25.0.15. That advisory urged customers to take exposed servers offline and noted that fixes would not be backported to version 24 or older releases.

**「Impact」** Administrators running PaperCut NG or MF must upgrade to version 26.0.8 or 25.0.15, as branch 24.x and earlier will receive no fixes, and they must inspect systems for compromise because applying the patch does not remediate an existing intrusion.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/">2026-12-25 — PaperCut Warns of AI-Assisted Zero-Day Attacks on NG and MF Servers</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#vulnerability`, `#patch`, `#remote code execution`

---

<a id="item-tech-news-6"></a>
### [Ansible Galaxy Taken Offline After Zero-Day Breach Targets GitHub OAuth Tokens](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html) ⭐️ 7.0/10

The Ansible Community team took Ansible Galaxy offline following a zero-day exploit that allowed attackers to run code on the registry&\#x27;s import workers and query its database for users&\#x27; GitHub OAuth tokens. Security analyses by StepSecurity and Lava Security date the compromise to December 7, where malicious collection uploads exploited \`ansible-doc\` execution to exfiltrate database credentials, admin password hashes, and cloud environment secrets directly via import error messages. While researchers found no definitive evidence that published collections were tampered with or that tokens were exfiltrated, Red Hat has disabled the documentation parsing feature and rotated internal credentials while the registry remains offline. Users who ever signed into Galaxy via GitHub are advised to revoke the OAuth app authorization in their GitHub settings and rotate their Galaxy publishing tokens.

rss · The Hacker News · Dec 29, 03:17

**「Ansible Galaxy and Import Mechanics」** Ansible Galaxy functions as the official public registry for publishing and distributing community-maintained Ansible automation code and collections. During ingestion, Galaxy&\#x27;s backend import workers automatically process uploaded collections using \`ansible-doc\`, a documentation generation tool that imports the collection&\#x27;s Python modules by default.

**「Immediate Actions and Downstream Impact」** Users who have ever signed in to Ansible Galaxy via GitHub should immediately revoke the service&\#x27;s access in their GitHub Authorized OAuth Apps settings and rotate publishing tokens, while self-hosted galaxy\_ng operators need to set run\_ansible\_doc = False and rotate import-worker credentials. The outage also blocks planned downstream updates, delaying the release of the Ansible community package 15.2.0 and collections such as community.general 14.2.0 until the registry is restored.

**Tags**: `#Security`, `#Ansible`, `#DevOps`, `#Supply Chain Security`, `#Open Source`

---

<a id="item-tech-news-7"></a>
### [mailcow Patches SOGo Flaw Allowing Unauthenticated Access to All Server Mailboxes](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html) ⭐️ 7.0/10

The mailcow project has released update 2026-12b to patch an unauthenticated file-read flaw in SOGo that is under active exploitation. Because SOGo holds Dovecot master credentials capable of signing into any mailbox, exposed container files permit total mailbox compromise across an affected server. The fix updates the sogo-mailcow \(5.12.14-2\) and dovecot-mailcow \(2.3.21.1-7\) container images, while upstream maintainer Alinto has not yet published an official fixed SOGo release.

rss · The Hacker News · Dec 29, 03:01

**「Architecture and Vulnerability History」** mailcow integrates SOGo by default to provide webmail, calendaring, and synchronization, configuring it with internal master credentials for Dovecot that allow access across all mailboxes. SOGo has faced active targeting before, including the exploitation of zero-click flaw CVE-2026-8496 earlier in the year.

**「Impact」** Administrators running mailcow must immediately run \`./update.sh\` to install version 2026-12b; those unable to update immediately must either disable SOGo or implement custom Nginx blocking rules to prevent unauthorized file access.

**Tags**: `#cybersecurity`, `#vulnerability`, `#open source`, `#mailcow`, `#sysadmin`

---

<a id="item-tech-news-8"></a>
### [Attackers Exploit LiteLLM Deployments to Steal AI Credentials and Mint Virtual Keys](https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html) ⭐️ 7.0/10

Cybersecurity researchers at Lupovis and Broadcom disclosed multiple attack campaigns targeting LiteLLM proxy deployments to extract AI provider credentials and cloud access tokens. In one intrusion, an attacker exploited the Next.js React2Shell flaw \(CVE-2025-55182\) to pivot into a Kubernetes cluster, steal a LiteLLM master key, mint a rogue virtual key with a $1,000,000 budget, and validate nine live AI provider keys. Additional observed vectors include blind SQL injection \(CVE-2026-42208\) targeting LiteLLM database tables and MCP-related command injection \(CVE-2026-42271\) against exposed gateway interfaces.

rss · The Hacker News · Dec 28, 16:27

**「Background」** LiteLLM serves as an open-source AI gateway that routes requests, manages rate limits and budgets, and centralizes upstream API credentials across multiple model providers. As reported in Horizon&\#x27;s November 16 digest, threat actors have increasingly targeted AI gateway deployments such as LiteLLM to harvest provider keys, with related vulnerabilities like CVE-2026-40217 recently added to CISA&\#x27;s Known Exploited Vulnerabilities catalog as noted in the November 19 digest.

**「Impact」** Organizations running internet-facing LiteLLM instances or sharing network namespaces with front-end web applications face credential exposure across upstream AI providers and connected cloud infrastructure, requiring immediate patching of CVE-2026-42208 and CVE-2026-42271, network isolation of gateway management endpoints, and rotation of master keys.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/11/cisa-warns-of-4-exploited-flaws-linked.html">2026-11-19 — CISA Adds Actively Exploited Apache Axis, LiteLLM, REDCap, and Synology Flaws to KEV</a></li>
<li><a href="https://thehackernews.com/2026/11/amazon-uncovers-ai-agent-campaign.html">2026-11-16 — Amazon Discovers AI Agent Campaign Harvesting API Keys from AI Infrastructure</a></li>

</ul>
</details>

**Tags**: `#Cybersecurity`, `#LiteLLM`, `#AI Safety`, `#Kubernetes Security`

---

<a id="item-tech-news-9"></a>
### [Nine Backdoored AdalFlow Releases on PyPI Deploy Persistent Credential Stealer](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html) ⭐️ 7.0/10

Threat actors published nine malicious versions of the AdalFlow library \(versions 1.1.5 through 1.1.13\) directly to the Python Package Index \(PyPI\) over a two-hour window, bypassing the project&\#x27;s GitHub repository. When imported, the malicious releases fetch a second-stage payload—falling back to encoded PyPI package descriptions if remote servers fail—to exfiltrate AI API keys, cloud tokens, SSH keys, browser data, and developer secrets. The malware also establishes persistence by dropping a .pth file in Python&\#x27;s site-packages directory to survive package uninstallation, alongside installing systemd, cron, or PAM backdoors if run with root privileges on Linux. PyPI has quarantined the package alongside SylphAI&\#x27;s related adalflow-runtime and adalflow-common distributions, leaving version 1.1.4 as the last clean release.

rss · The Hacker News · Dec 28, 16:09

**「Background」** AdalFlow is an open-source Python library developed by SylphAI designed to optimize large language model prompts. Python interpreters automatically execute code found inside .pth files located within site-packages during startup, making them a common vector for persistence even after an offending package is removed.

**「Impact」** Developers and build pipelines that imported AdalFlow versions 1.1.5 to 1.1.13 must treat their environments as compromised, audit for persistence files like zzzz\_adlrt.pth, pin dependencies back to version 1.1.4, and immediately rotate any cloud, Git, registry, or AI API credentials stored on those systems.

**Tags**: `#Supply Chain Security`, `#PyPI`, `#Python`, `#Cybersecurity`, `#Artificial Intelligence`

---

<a id="item-tech-news-10"></a>
### [Google Restricts Gemini Models from Cracking Cryptographic Schemes](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html) ⭐️ 7.0/10

Google has updated its Generative AI Prohibited Use Policy and begun deploying safeguards in its latest Gemini models, Carbon and Neon, to prohibit breaking cryptographic schemes, weakening underlying hardness assumptions, or reducing gaps between computational complexity classes. Developed following discussions with defenders and the U.S. government, the restrictions follow similar curbs recently instituted by Anthropic and OpenAI. While the controls will permit educational study and defensive tasks such as post-quantum cryptography migration, Google acknowledged that dual-use cryptanalysis prompts may trigger unintended refusals as it works to refine false-positive rates.

rss · The Hacker News · Dec 28, 15:47

**「Background」** Leading AI laboratories have recently moved to restrict frontier models from aiding cryptanalysis as concerns mount over automated discovery of algorithmic vulnerabilities. Both Anthropic and OpenAI updated their usage policies in prior weeks to ban using their systems to develop or improve attacks against widely used cryptography.

**「Impact」** Researchers and security practitioners conducting legitimate dual-use cryptanalysis or mathematical proof generation face potential false-positive refusals, though defensive operations such as migrating code to post-quantum cryptography libraries remain explicitly permitted.

<details><summary>References</summary>
<ul>
<li>Usage policies | OpenAI</li>
<li>Anthropic Cryptographic Attacks Ban: What Claude Blocks | explainx.ai Blog</li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#cryptography`, `#ai safety`, `#cybersecurity`, `#google gemini`

---