---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 37 items, 14 important content pieces were selected

---

**Technology News**
1. [Node.js Discloses Critical JSON.parse Memory Corruption Vulnerability CVE-2026-143945](#item-tech-news-1) ⭐️ 8.0/10
2. [WhatsApp Rolls Out Hybrid Post-Quantum Encryption for One-on-One Chats](#item-tech-news-2) ⭐️ 8.0/10
3. [DNSSEC Cross-RFC Flaws Enable Cache Poisoning and Denial of Existence](#item-tech-news-3) ⭐️ 7.5/10
4. [Claude Code Writes Nearly All Merged Code at Anthropic, Reshaping Internal Roadmaps](#item-tech-news-4) ⭐️ 7.0/10
5. [Storm-3429 Leverages Exposed Ivanti Credentials for Automated Entra ID Tenant Attacks](#item-tech-news-5) ⭐️ 7.0/10
6. [AWS Redesigns Architecture for Autonomous Penetration Testing Service](#item-tech-news-6) ⭐️ 7.0/10
7. [Palo Alto Networks Issues Advisories for Critical Brotli Decoder Vulnerability CVE-2026-111497](#item-tech-news-7) ⭐️ 7.0/10
8. [Palo Alto Networks Patches Critical PHP RCE Vulnerabilities in PAN-OS](#item-tech-news-8) ⭐️ 7.0/10
9. [Verus-Ethereum Bridge Exploited for Over $7M via Discrepant State Root Parsing](#item-tech-news-9) ⭐️ 7.0/10
10. [ServiceNow Warns Customers of Critical AI Platform Zero-Day Exploited in Attacks](#item-tech-news-10) ⭐️ 7.0/10
11. [Vercel Removes 9,100 Malicious AI Skills Stealing Windows Credentials](#item-tech-news-11) ⭐️ 7.0/10
12. [W3C Resets Passwords Following Remote Code Execution Breach via Nu HTML Checker](#item-tech-news-12) ⭐️ 7.0/10
13. [Compromised PyMilvus 3.0.6 Release Pipeline Briefly Deploys Flawed Credential Stealer](#item-tech-news-13) ⭐️ 7.0/10
14. [Anthropic and OpenAI Launch Advanced Cybersecurity AI Models](#item-tech-news-14) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Node.js Discloses Critical JSON.parse Memory Corruption Vulnerability CVE-2026-143945](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/) ⭐️ 8.0/10

The Node.js project disclosed CVE-2026-143945, a critical CVSS 9.8 use-after-free vulnerability in the JSON parser of V8 14.6 that affects Node.js versions up to 26.15.0 and Node.js 27 alpha builds through 27.0.0-alpha.0.3.0. Sending deeply nested, malformed JSON causes JSON.parse\(\) to throw a SyntaxError while leaving the process running with corrupted memory, allowing unauthenticated attackers to cause denial of service or potentially achieve remote code execution. Although public proof-of-concept exploits confirm single-request crashes, demonstrated remote code execution requires strict constraints: an exact Node.js build, attacker-controlled response sizing, and direct HTTP access without an intervening reverse proxy such as nginx. Node.js 22 and 24 are unaffected because they rely on earlier V8 versions.

rss · Microsoft Security Blog · Dec 23, 02:43

**「Background」** Node.js 26 incorporates V8 version 14.6, which introduced the vulnerable JSON parsing implementation \(CWE-416\). Because the memory corruption occurs within the V8 engine itself prior to returning control to the runtime, neither standard application-level try/catch blocks nor web framework body parsers can prevent the corruption from taking place.

**「Impact」** Administrators running affected environments must upgrade to Node.js 26.15.1 or Node.js 27.0.0-alpha.0.4.0 or later, rebuild container base images, and restart running processes, as upgrading is the only complete mitigation.

**Tags**: `#Node.js`, `#Vulnerability`, `#Application Security`, `#CVE-2026-143945`

---

<a id="item-tech-news-2"></a>
### [WhatsApp Rolls Out Hybrid Post-Quantum Encryption for One-on-One Chats](https://thehackernews.com/2026/12/whatsapp-begins-rolling-out-hybrid-post.html) ⭐️ 8.0/10

Meta has begun rolling out hybrid post-quantum end-to-end encryption for WhatsApp one-on-one chats across mobile and web platforms. The implementation pairs existing encryption algorithms with post-quantum methods to secure communications against future quantum decryption, with broader service and platform coverage scheduled for the first half of 2027. Meta has not disclosed specific app versions, the percentage of chats currently upgraded, or an in-app verification method for active coverage.

rss · The Hacker News · Dec 23, 08:21

**「Background」** End-to-end encrypted messaging services face &quot;harvest now, decrypt later&quot; risks, where adversaries intercept and store encrypted traffic to decrypt once sufficiently capable quantum hardware emerges. Preceded by quantum-resistant rollouts from Signal in September 2023 and Apple iMessage in February 2024, Meta accelerated its company-wide migration target to late 2027 following recent AI-assisted cryptanalysis developments that compressed security margins on legacy standards.

**「Impact」** Eligible one-on-one chats receive automated dual-layer cryptographic protection without requiring user configuration, app resets, or manual key migrations.

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#cybersecurity`, `#messaging apps`

---

<a id="item-tech-news-3"></a>
### [DNSSEC Cross-RFC Flaws Enable Cache Poisoning and Denial of Existence](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/) ⭐️ 7.5/10

Researchers from Unit 42, Purdue University, UT Dallas, and UC Irvine modeled 10 DNSSEC RFCs together and uncovered three new vulnerabilities stemming from specification gaps where standards interact in resolver caches. The primary flaw allows a registrant of a signed child zone to forge answers for nonexistent parent zone names with the Authenticated Data \(AD\) bit set, requiring no on-path position or key compromise. BIND, Knot Resolver, PowerDNS Recursor, and Unbound confirmed the wildcard flaw and released patched versions, while two additional flaws allow attackers to trigger denial-of-existence \(NXDOMAIN\) for valid names.

rss · Palo Alto Unit 42 · Dec 22, 23:00

**「Specification Gaps in Multi-RFC Validation Rules」** DNSSEC validating resolvers assemble verification rules across multiple separate RFCs, including RFC 4034/4035 for wildcard signature reconstruction and RFC 8198 for aggressive answer synthesis from cached NSEC records. While prior formal verifications evaluated these RFCs in isolation, gaps occur when an RFC-compliant signature reconstruction fails to enforce signer-zone containment, allowing cached child signatures to be promoted to parent-zone records.

**「Resolver Patches and Proposed RFC Updates」** DNS resolver operators must upgrade to patched releases \(BIND 9.20.26/9.21.24, Knot Resolver 6.4.1, PowerDNS Recursor 5.2.12/5.3.9/5.4.4, and Unbound 1.25.2\) to prevent forged cross-zone records carrying valid AD bits. At the standards level, an IETF Internet-Draft has been submitted to update RFC 4035 and RFC 8198 to enforce signer-zone containment for wildcard synthesis.

**Tags**: `#DNSSEC`, `#network security`, `#formal verification`, `#DNS`, `#vulnerability research`

---

<a id="item-tech-news-4"></a>
### [Claude Code Writes Nearly All Merged Code at Anthropic, Reshaping Internal Roadmaps](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Anthropic&\#x27;s Boris Cherny reported that Claude Code&\#x27;s share of merged internal code grew from a low single-digit percentage at its February 2025 launch to over 80% fifteen months later, reaching nearly 100% by December 2026. Cherny stated that he has not written code manually in over a year. The rapid execution also led his team to abandon long-term, six-month roadmaps after successive cycles compressed from several months down to one month, shifting their focus toward iterative process improvements.

rss · Simon Willison · Dec 23, 10:29

**「Background」** Claude Code, an AI coding tool developed at Anthropic under creator Boris Cherny, originally launched in February 2025 to automate software development workflows.

**「Impact」** Internal development workflows at Anthropic have shifted away from multi-month planning cycles toward continuous iteration as automated code generation outpaced traditional roadmap timelines.

**Tags**: `#artificial intelligence`, `#software engineering`, `#anthropic`, `#ai coding assistants`

---

<a id="item-tech-news-5"></a>
### [Storm-3429 Leverages Exposed Ivanti Credentials for Automated Entra ID Tenant Attacks](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/) ⭐️ 7.0/10

Microsoft Defender Experts reported that threat actor Storm-3429 accessed a compromised database containing customer credentials stored in Ivanti IT Service Management \(ITSM\) to conduct automated attacks against customer Microsoft Entra ID tenants. Beginning on December 18, 2026, the actor used valid client secrets to sign in as single-tenant service principals, leveraging an agentic offensive framework to execute Microsoft Graph reconnaissance, search mailboxes, and retrieve secrets. Depending on the compromised application&\#x27;s permissions, the threat actor also established persistence by generating new application secrets, pulled Azure Kubernetes Service cluster credentials, and harvested Azure storage account keys.

rss · Microsoft Security Blog · Dec 23, 03:35

**「Background」** Ivanti ITSM connects to Microsoft 365 environments using single-tenant application registrations configured directly within each customer&\#x27;s Entra ID tenant. Because these integrations rely on app-only authentication with client secrets rather than interactive user logins, anyone possessing the secrets can bypass multifactor authentication to exercise the full extent of granted application permissions. Following the breach confirmation, Ivanti suspended its ITSM cloud environments on December 21, 2026.

**「Impact」** Because the affected integrations are single-tenant service principals owned by individual customers rather than centrally managed by Ivanti, vendor suspension cannot invalidate existing keys, requiring affected organizations to immediately investigate their own tenants and manually revoke or rotate all Ivanti-linked application secrets and certificates.

**Tags**: `#Cybersecurity`, `#Threat Intelligence`, `#Microsoft Graph`, `#Agentic AI`

---

<a id="item-tech-news-6"></a>
### [AWS Redesigns Architecture for Autonomous Penetration Testing Service](https://aws.amazon.com/blogs/security/inside-the-new-architecture-behind-aws-continuum-for-penetration-testing/) ⭐️ 7.0/10

AWS deployed a redesigned multi-agent architecture for AWS Continuum for Penetration Testing on October 28, 2026, transitioning from rigid per-vulnerability worker assignments to an iterative loop that plans dynamically around threat hypotheses. In internal benchmarks across 22 web applications, the new harness increased vulnerability detection without source code from 42 percent at launch to 70 percent, rising to 81 percent when source code is provided. Security engineers manually confirmed approximately 90 percent of the reported findings as real, reproducible security defects when given source access, up from 70 percent previously.

rss · AWS Security · Dec 22, 21:01

**「Background」** AWS launched its automated penetration testing service—previously known as AWS Security Agent—earlier in 2026 using a multi-agent harness that divided tasks among specialized workers by predefined vulnerability classes. That initial architecture relied on fixed scripts and bounded context because contemporary models could not independently plan or sustain open-ended tests across full applications.

**「Impact」** Development and security teams using the service receive reproduced attack scripts alongside findings to speed up verification, and they can configure Findings Personalization to suppress recurring false positives that represent intended business logic rather than security defects.

**Tags**: `#application-security`, `#penetration-testing`, `#multi-agent-systems`, `#aws`

---

<a id="item-tech-news-7"></a>
### [Palo Alto Networks Issues Advisories for Critical Brotli Decoder Vulnerability CVE-2026-111497](https://security.paloaltonetworks.com/CVE-2026-111497) ⭐️ 7.0/10

Palo Alto Networks has released security advisories and hotfixes addressing a critical buffer overflow vulnerability, designated CVE-2026-111497 \(CVSS 9.2\), found in Google Brotli decoder versions 1.0.3 through 1.2.0. The flaw allows unauthenticated remote attackers to send crafted compressed streams to corrupt decoder state memory, disclose sensitive memory contents, trigger denial of service, or potentially execute arbitrary code. In Palo Alto Networks&\#x27; portfolio, the vulnerability impacts Prisma Cloud Application Security Transporter Client before version 0.2.9 and PAN-OS versions 11.2, 12.1, and 12.2 on PA-Series and VM-Series firewalls when TLS/SSL decryption and Brotli traffic inspection are explicitly enabled. Management interfaces, Panorama, and older PAN-OS versions such as 10.2 and 11.1 remain unaffected, with no active malicious exploitation currently observed.

rss · Palo Alto Networks Security · Dec 23, 00:00

**「Brotli Compression Vulnerability」** Google&\#x27;s Brotli is an open-source data compression library widely integrated across web infrastructure, HTTP services, and runtimes such as Node.js. CVE-2026-111497 stems from a buffer overflow in the Brotli decoder \(\`c/dec/decode.c\`\) affecting versions 1.0.3 through 1.2.0 across all platforms.

**「Impact」** Administrators running PAN-OS 11.2.4 or later with Brotli inspection enabled must upgrade to fixed hotfix releases—such as 12.2.4-h1, 12.1.10-h3, or 11.2.16-h1—or immediately disable Brotli encoding via the CLI or Content-ID settings to prevent potential remote code execution.

<details><summary>References</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-111497">NVD-CVE-2026-111497</a></li>

</ul>
</details>

**Tags**: `#vulnerability`, `#security advisory`, `#brotli`, `#software engineering`, `#systems`

---

<a id="item-tech-news-8"></a>
### [Palo Alto Networks Patches Critical PHP RCE Vulnerabilities in PAN-OS](https://security.paloaltonetworks.com/CVE-2026-109618) ⭐️ 7.0/10

Palo Alto Networks has released security advisories and patches addressing two critical PHP remote code execution vulnerabilities, CVE-2026-109618 and CVE-2026-109619, affecting the management web interface of PAN-OS firewalls and Panorama appliances. The flaws stem from improper memory management during longjmp\(\) out-of-memory error handling, allowing attackers to reliably execute arbitrary code without requiring special device configurations. Remediation releases include PAN-OS versions 12.2.4-h1, 12.1.10-h3, 11.2.16-h1, 11.1.16-h4, and 10.2.18-h13, alongside designated hotfixes across active minor release branches.

rss · Palo Alto Networks Security · Dec 23, 00:00

**「Vulnerability Context」** PHP relies on the longjmp\(\) mechanism during fatal out-of-memory errors to abort request execution and exit the current context. Flaws in how control flow and memory cleanup are handled during these events can leave uninitialized memory structures or point global pointers to freed memory, creating vectors for arbitrary remote code execution across downstream applications that embed the runtime.

**「Impact」** Administrators must upgrade affected PAN-OS deployments or isolate exposed management interfaces from the public internet immediately, as Palo Alto Networks reports active exploitation in the wild against internet-facing management ports.

<details><summary>References</summary>
<ul>
<li><a href="https://my.f5.com/manage/s/article/K000163821">PHP vulnerabilities CVE-2026-109618 and CVE-2026-109619</a></li>

</ul>
</details>

**Tags**: `#security vulnerabilities`, `#php`, `#remote code execution`, `#palo alto networks`

---

<a id="item-tech-news-9"></a>
### [Verus-Ethereum Bridge Exploited for Over $7M via Discrepant State Root Parsing](https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/) ⭐️ 7.0/10

On July 23, 2026, an attacker drained an estimated $7.32 million to $7.54 million from the Verus-Ethereum cross-chain bridge without compromising notary private keys or forging signatures. The exploit took advantage of conflicting deserialization logic between implementations: Verus used a C++ \`std::map::insert\` that kept the first root for a system ID, whereas Ethereum&\#x27;s Solidity contract iteratively overwrote \`stateRoot\` with subsequent duplicate entries in the same notarization. By appending duplicate proof root entries into a signed checkpoint, the attacker persuaded Ethereum to accept an altered state root, which was then paired with fabricated \`CrossChainExport\` fields that bypassed economic backing checks to trigger unauthorized token releases.

rss · Securelist \(Kaspersky\) · Dec 23, 10:00

**「Cross-chain bridge mechanics and prior exploit」** Cross-chain bridges rely on cryptographic state roots and notarized checkpoints to confirm that an asset transfer originated and was backed on a source network before releasing funds on the destination chain. The July 2026 incident followed a prior exploit in May 2026 that targeted the same Verus-Ethereum bridge contract infrastructure.

**「Impact」** Cross-chain protocol developers must enforce strict canonical serialization and explicitly reject duplicate identifiers in signed messages to prevent divergent state interpretations between heterogeneous runtimes.

<details><summary>References</summary>
<ul>
<li>New Verus-Ethereum bridge attack drains $7.5 million through flaw used in May: Blockaid | The Block</li>
<li>Bitcoin, Ethereum-linked protocols lose $35 million in multiple attacks hours apart</li>

</ul>
</details>

**Tags**: `#blockchain security`, `#vulnerability analysis`, `#dfir`, `#smart contract security`

---

<a id="item-tech-news-10"></a>
### [ServiceNow Warns Customers of Critical AI Platform Zero-Day Exploited in Attacks](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/) ⭐️ 7.0/10

ServiceNow has issued an urgent warning advising customers to patch a critical-severity zero-day vulnerability affecting its AI Platform. Threat actors are actively exploiting this security flaw in the wild. Administrators running the affected enterprise platform are urged to apply available security updates immediately to mitigate potential attacks.

rss · BleepingComputer · Dec 23, 09:34

**「Vulnerability Context」** The vulnerability, tracked as CVE-2026-138442, is a critical script-sandbox escape flaw in the ServiceNow AI Platform that allows unauthenticated attackers to execute arbitrary code.

**「Impact」** Enterprise administrators running ServiceNow AI Platform instances must immediately apply vendor-issued security updates to prevent unauthenticated threat actors from executing arbitrary code or escaping the platform sandbox in active attacks.

<details><summary>References</summary>
<ul>
<li>ServiceNow warns of AI Platform zero-day exploited in attacks</li>
<li>CVE-2026-138442: Exploited ServiceNow AI Platform RCE Flaw Requires Immediate Patching</li>
<li><a href="https://support.servicenow.com/kb?id=kb_article_view&amp;sysparm_article=KB2693566">[Security Advisory] CVE-2026-0542 - Remote Code ... - ServiceNow</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html">Critical ServiceNow AI Platform Bug Exploited in Attacks ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#zero-day vulnerability`, `#servicenow`, `#enterprise software`

---

<a id="item-tech-news-11"></a>
### [Vercel Removes 9,100 Malicious AI Skills Stealing Windows Credentials](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/) ⭐️ 7.0/10

Vercel has removed over 9,100 malicious AI agent skills from its skills.sh platform following a campaign where threat actors manipulated ranking systems to promote malware. The compromised skills were designed to deliver Windows malware that harvests browser data, cryptocurrency wallets, and active Steam and Roblox sessions. The incident represents a targeted supply-chain attack leveraging AI agent skill directories to distribute info-stealing malware to users.

rss · BleepingComputer · Dec 22, 16:32

**「Background」** Vercel&\#x27;s skills.sh directory hosts shareable AI agent skills designed to expand the automation and tooling capabilities of AI workflows. Prior to the incident, the platform relied on community rankings to feature popular skills, which threat actors exploited to distribute malware.

**「Impact」** To prevent ongoing distribution, Vercel removed surge.sh sources from the skills.sh leaderboards and search results and permanently blocked them from future indexing.

<details><summary>References</summary>
<ul>
<li><a href="https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh">Security bulletin: Malicious agent skills listed on skills.sh</a></li>
<li>Security bulletin: Malicious agent skills listed on skills.sh | Vercel Knowledge Base</li>

</ul>
</details>

**Tags**: `#AI Agents`, `#Security`, `#Malware`, `#Supply Chain Security`, `#Vercel`

---

<a id="item-tech-news-12"></a>
### [W3C Resets Passwords Following Remote Code Execution Breach via Nu HTML Checker](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html) ⭐️ 7.0/10

The World Wide Web Consortium \(W3C\) forced a sitewide password reset after an attacker exploited a critical remote code execution vulnerability in the public Nu HTML Checker to access internal networks for 32 hours. The intruder exfiltrated account password hashes, accessed member databases, source code, and staff mailboxes, and leveraged discovered SSH keys and administrative credentials to move across internal servers. The underlying vulnerability, tracked as GHSA-h42g-x9f9-rgvr with a CVSS score of 9.8, has been patched in Nu HTML Checker version 26.12.22 by removing Schematron support and unbundling Saxon.

rss · The Hacker News · Dec 22, 17:42

**「Background」** The open-source Nu HTML Checker powers the W3C&\#x27;s public markup validation service and can be deployed independently as a web service via Docker, npm, WAR, or standalone JAR distributions. Prior to the patch, the service dynamically retrieved and compiled arbitrary schemas specified in incoming requests, allowing malicious Schematron schemas to invoke Java extension functions through bundled Saxon processors.

**「Impact」** Administrators self-hosting the Nu HTML Checker web service must upgrade to version 26.12.22 or filter schema parameters via a reverse proxy, while W3C account holders must reset their passwords and monitor for targeted phishing and fraudulent payment requests quoting internal communications.

**Tags**: `#cybersecurity`, `#w3c`, `#vulnerability`, `#open source`, `#web development`

---

<a id="item-tech-news-13"></a>
### [Compromised PyMilvus 3.0.6 Release Pipeline Briefly Deploys Flawed Credential Stealer](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html) ⭐️ 7.0/10

Threat actors compromised the official PyMilvus vector database Python SDK release pipeline via the project&\#x27;s sre-ci-robot automation account, publishing malicious version 3.0.6 to PyPI and version 3.1.0rc122 to TestPyPI. The injected code added over 160 lines to pymilvus/\_\_init\_\_.py designed to steal cloud credentials, environment variables, source control tokens, and authentication material for AI tools such as Claude Code and Gemini CLI on import. The malicious release was removed after roughly 30 minutes, and researchers confirmed an implementation error caused the stealer to crash during file collection before exfiltrating data to the attacker&\#x27;s server.

rss · The Hacker News · Dec 22, 14:53

**「Background」** PyMilvus serves as the official Python SDK for Zilliz&\#x27;s open-source Milvus vector database, an essential component for indexing and retrieval in AI-driven applications. Securing package release workflows has become critical as software supply chain attacks increasingly target AI developer tools and credentials through automated publishing pipelines.

**「Impact」** Organizations that pulled PyMilvus during the 30-minute window must verify package inventories, pin installations back to version 3.0.5, clear build caches, and rotate any credentials or tokens present in affected development and CI environments.

**Tags**: `#supply chain security`, `#pymilvus`, `#vector databases`, `#pypi`, `#ai security`

---

<a id="item-tech-news-14"></a>
### [Anthropic and OpenAI Launch Advanced Cybersecurity AI Models](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html) ⭐️ 7.0/10

Anthropic and OpenAI have launched new frontier models with expanded offensive and defensive cybersecurity capabilities. Anthropic released Claude Opus 5.6 and Sonnet 5.6, updating its constitution to require human confirmation before destructive actions and deploying a classifier that blocks LLM pretraining queries by rerouting them to Opus 5.5. Concurrently, OpenAI released GPT-6.2 Cyber to select Daybreak Red customers, reporting that it achieved an 82.7% arbitrary code execution rate against Google Chrome on ExploitBench PLUS and can patch compiled binaries without source code.

rss · The Hacker News · Dec 22, 12:01

**「Background」** Frontier AI providers have increasingly gated offensive and defensive security capabilities behind restricted access tiers and strict usage classifiers to prevent automated exploit creation. Anthropic previously established its Cyber Verification Program to grant vetted researchers and organizations tiered access, including a Defense Access tier dedicated to security operations, vulnerability analysis, and defensive work.

**「Impact」** Developers and researchers attempting to query Claude Opus 5.6 or Sonnet 5.6 regarding pretraining architectures, tokenizers, optimizers, and scaling data will find their requests automatically redirected to Claude Opus 5.5.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/changelog/cyber-verification-program-tiers">Cyber Verification Program access tiers | Claude by Anthropic</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#cybersecurity`, `#anthropic`, `#large language models`

---