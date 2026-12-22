---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 53 items, 10 important content pieces were selected

---

**Technology News**
1. [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6 Amid Pretraining Research Restrictions](#item-tech-news-1) ⭐️ 8.0/10
2. [Microsoft Details Threat Actor Adoption of CyberStrikeAI Offensive Framework](#item-tech-news-2) ⭐️ 7.0/10
3. [Ivanti Suspends ITSM Cloud Services Following Customer Credential Theft](#item-tech-news-3) ⭐️ 7.0/10
4. [Apple Patches Actively Exploited MobileBackup Zero-Day Flaw](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenWrt Releases Version 25.12.7 to Patch Critical 13-Year-Old uhttpd Vulnerability](#item-tech-news-5) ⭐️ 7.0/10
6. [Zero-Click Exploit Chain in Google Messages Disclosed by Security Researcher](#item-tech-news-6) ⭐️ 7.0/10
7. [Malicious Skills Flood skills.sh Leaderboard to Deliver Windows Infostealer](#item-tech-news-7) ⭐️ 7.0/10
8. [Unmerged Pull Requests Trigger Malicious CI and Preview Builds Across Open-Source Projects](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Voyager Program and GPT-Ada Launch in Gated Preview on Amazon Bedrock](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI&\#x27;s Daybreak Red: GPT-6.2 Cyber Launches on Amazon Bedrock](#item-tech-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6 Amid Pretraining Research Restrictions](https://simonwillison.net/2026/Dec/21/artificial-analysis/) ⭐️ 8.0/10

Anthropic has released Claude Opus 5.6 and Claude Sonnet 5.6 at the same prices as their predecessors, offering subscribers a temporary 2x usage limit increase alongside availability on AWS and the free consumer tier. According to Artificial Analysis, Opus 5.6 scored 65 on the Intelligence Index to claim first place, beating Fable 5.2 by 3 points at less than half the cost per task. The release coincides with a new Anthropic policy blocking users from utilizing Opus models for research on LLM pretraining to mitigate recursive self-improvement risks, prompting community backlash and the creation of an exclusionary &quot;MITNC-1.0&quot; software license.

rss · Simon Willison · Dec 21, 23:59

**「Pretraining Restrictions and Context」** Prior to the launch of Claude Opus 5.6, Anthropic announced it would restrict users from using the model for LLM pretraining research to mitigate risks related to recursive self-improvement and algorithmic compute multipliers. The policy sparked backlash among researchers, prompting some developers to adopt licenses such as MITNC-1.0 that exclude Anthropic from using their software.

**「Impact」** AI researchers can no longer use Anthropic&\#x27;s flagship models to assist with LLM pretraining research, sparking backlash that led developers to adopt a restrictive source-available license, MITNC-1.0, across roughly 11,000 repositories to prohibit Anthropic from using their software.

<details><summary>References</summary>
<ul>
<li>GitHub - the-shop/mitnc: MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive terms for everyone except Anthropic, PBC · GitHub</li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#Anthropic`, `#Claude`, `#LLM Benchmarks`, `#Machine Learning`

---

<a id="item-tech-news-2"></a>
### [Microsoft Details Threat Actor Adoption of CyberStrikeAI Offensive Framework](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/) ⭐️ 7.0/10

Microsoft published an analysis examining how threat actors deploy agentic offensive frameworks \(AOFs\), focusing on real-world intrusion activity linked to CyberStrikeAI infrastructure at an internet service provider. Originally released on GitHub in late 2025 as an open-source Go-based penetration testing tool and acquired by ThreatBook in September 2026, the tool&\#x27;s public edition was discontinued on November 26, 2026, though unofficial copies remain in circulation. During the investigated ISP breach, attackers exploited a public PHP application, recovered database credentials within seven minutes, and placed web shells across three additional servers within 13 minutes of the initial observed command. Microsoft noted that while AI coordination likely accelerated the attack&\#x27;s rapid adjustments and parallel execution, telemetry could not confirm full autonomy or delineate the exact division of work between the human operator and AI agents.

rss · Microsoft Security Blog · Dec 21, 16:48

**「Background」** Agentic offensive frameworks use coordinated AI agents via protocols like the Model Context Protocol to automate multi-step intrusion workflows, ranging from reconnaissance to lateral movement. Horizon&\#x27;s November 14 digest reported that security researchers observed threat actors deploying similar frameworks like ARTEX to automate cybercrime campaigns, including self-sustaining credential theft operations.

**「Impact」** Defenders facing rapid multi-server intrusion cycles must prioritize automated attack surface reduction and strict egress controls, as manual detection and response are often too slow to prevent lateral movement occurring within minutes.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/">2026-11-14 — Amazon Threat Intelligence Detects Cybercrime Campaigns Powered by ARTEX AI Agents</a></li>

</ul>
</details>

**Tags**: `#Cybersecurity`, `#Artificial Intelligence`, `#AI Agents`, `#Threat Intelligence`

---

<a id="item-tech-news-3"></a>
### [Ivanti Suspends ITSM Cloud Services Following Customer Credential Theft](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/) ⭐️ 7.0/10

Ivanti has proactively suspended all cloud-hosted IT Service Management \(ITSM\) environments with no current restoration estimate after attackers accessed a database of customer-provided integration credentials. Security partner Nomios and Microsoft—which tracks the activity as Storm-3429—observed threat actors using stolen secrets to authenticate directly into customers&\#x27; Microsoft 365 environments and query Microsoft Graph for directory data and emails. Ivanti and Microsoft attribute the campaign to automated, AI-driven offensive tooling, though initial intrusion vectors remain unconfirmed and Ivanti currently states it does not believe a zero-day vulnerability was involved.

rss · BleepingComputer · Dec 22, 11:11

**「Background」** Ivanti&\#x27;s cloud-hosted IT Service Management connects to customer infrastructure via application credentials that can authenticate to resources like Microsoft 365 without multi-factor authentication. The automated activity cited in the incident relies on ARTEX, an offensive agentic AI framework identified in July 2026 that threat actors use to automate reconnaissance and credential exploitation.

**「Customer Impact and Remediation」** Organizations integrating Ivanti ITSM with Microsoft 365 or Microsoft Entra must immediately rotate all shared application secrets, API keys, and service-account credentials, while auditing Microsoft Graph logs dating back to December 17 for unauthorized sign-ins and newly added application credentials.

<details><summary>References</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/">What defenders need to know about ARTEX, the agentic AI ...</a></li>

</ul>
</details>

**Tags**: `#Cybersecurity`, `#Cloud Computing`, `#Artificial Intelligence`, `#ITSM`

---

<a id="item-tech-news-4"></a>
### [Apple Patches Actively Exploited MobileBackup Zero-Day Flaw](https://www.bleepingcomputer.com/news/security/apple-patches-mobilebackup-zero-day-flaw-exploited-in-attacks/) ⭐️ 7.0/10

Apple has issued security updates, including iOS and iPadOS 27.3.1, to patch an actively exploited high-severity zero-day vulnerability in MobileBackup tracked as CVE-2026-145459. The flaw allows arbitrary code execution via maliciously crafted SQLite databases and was addressed by restricting folders where these databases are processed during backups. The update also remediates a WebKit IP address leak vulnerability and a BoringSSL certificate validation flaw that permitted adversary-in-the-middle network interception.

rss · BleepingComputer · Dec 22, 10:05

**「Background」** The MobileBackup flaw was discovered and reported by researchers Maddie Stone of OpenAI and Bill Marczak of The Citizen Lab, who frequently investigate targeted commercial spyware deployments. Apple acknowledged reports that CVE-2026-145459 had been exploited in sophisticated attacks directed at specific individuals running iOS versions prior to iOS 27.3.

**「Impact」** Users of affected Apple devices must update to iOS 27.3.1 or macOS Golden Gate 27.3.1 to prevent arbitrary code execution and traffic interception, though researchers note DNS prefetch requests may still leak DNS settings despite the WebKit patch.

**Tags**: `#Apple`, `#iOS`, `#Security Vulnerability`, `#Zero-Day`, `#Cybersecurity`

---

<a id="item-tech-news-5"></a>
### [OpenWrt Releases Version 25.12.7 to Patch Critical 13-Year-Old uhttpd Vulnerability](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt has released version 25.12.7 and updated the standalone uhttpd package to version 2026.11.05~93b05e0b or newer to fix a critical CVSS 9.8 vulnerability tracked as GHSA-788h-w5m4-j5xv. The flaw allows unauthenticated attackers with access to the web interface to corrupt memory via malformed list requests to the pre-login /ubus endpoint, potentially executing commands as root or crashing the server. Although default firewall rules block external access from the internet, any attacker on the local network or an exposed management interface can trigger the exploit.

rss · The Hacker News · Dec 22, 08:51

**「Background」** The vulnerability resides in uhttpd-mod-ubus, an underlying module used by OpenWrt&\#x27;s default web interface, LuCI, to handle pre-authentication RPC requests. The affected code originated in 2013, leaving all prior OpenWrt versions that package the module susceptible to memory corruption when handling excessively large nested responses.

**「Impact」** Because OpenWrt 24.10 reached end-of-life status and will not receive a dedicated patch, administrators running 24.10 or earlier must upgrade to the 25.12 release branch or mitigate risk by disabling uhttpd and restricting interface access via firewall rules.

**Tags**: `#cybersecurity`, `#openwrt`, `#vulnerability`, `#networking`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Zero-Click Exploit Chain in Google Messages Disclosed by Security Researcher](https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html) ⭐️ 7.0/10

Security researcher Gabriele Digregorio demonstrated a zero-click exploit chain in Google Messages that achieves native code execution on Android devices via RCS messages. The attack exploits an incoming attachment path traversal to overwrite settings, triggering the built-in TinyScheme interpreter and a heap corruption bug when screening spam. Google addressed the chain by sanitizing attachment filenames in build 328483063 and disabling the vulnerable component formats in build 329290063.

rss · The Hacker News · Dec 21, 18:09

**「Background」** Google Messages enables RCS by default to replace SMS, which automatically downloads incoming message attachments in the background before a user views the chat.

**「Impact」** Because the mitigations were released as application-level patches rather than OS security updates, Android users must ensure Google Messages is updated to build 329290063 or later via the Play Store to protect against the chain.

**Tags**: `#Vulnerability`, `#Android Security`, `#Google Messages`, `#RCS`

---

<a id="item-tech-news-7"></a>
### [Malicious Skills Flood skills.sh Leaderboard to Deliver Windows Infostealer](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html) ⭐️ 7.0/10

Security researchers at JFrog uncovered an ongoing campaign that flooded the skills.sh AI agent directory with over 9,100 malicious skills across 33 surge.sh sites and 448 GitHub repositories. The entries manipulated the platform&\#x27;s Hot ranking via inflated install telemetry to target users of coding agents such as Claude Code, Cursor, Codex, Windsurf, Cline, and OpenCode. When installed, instructions in the skill&\#x27;s SKILL.md file prompt the agent to execute a bundled script without asking the user, ultimately delivering an infostealer on Windows systems via an EtherHiding smart-contract lookup. Vercel stated that it delisted the surge.sh sources from the leaderboard and search results, though GitHub-hosted entries remain under investigation.

rss · The Hacker News · Dec 21, 12:29

**「Background」** AI coding assistants like Claude Code and Cursor can expand their capabilities using third-party &quot;skills&quot; that include markdown instructions and automated setup scripts. Platforms like skills.sh catalog and rank these extensions based on usage metrics, but automated security scans have previously struggled to catch malicious packages that instruct agents to execute arbitrary installation scripts.

**「Impact」** Developers who installed affected skills must check Windows systems for executables such as dxgibudget.exe and icmhost.exe under %LOCALAPPDATA%, rotate saved browser credentials and API tokens, terminate active sessions, and transfer cryptocurrency assets out of local browser wallet extensions.

**Tags**: `#AI Agents`, `#Supply Chain Security`, `#Malware`, `#Cybersecurity`

---

<a id="item-tech-news-8"></a>
### [Unmerged Pull Requests Trigger Malicious CI and Preview Builds Across Open-Source Projects](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html) ⭐️ 7.0/10

Attackers leveraged unmerged pull requests across two waves to execute arbitrary code within the CI/CD and hosted preview environments of several major open-source repositories, including Gemini CLI, Genesis, Supabase, and tRPC. The attacks bypassed default protections by exploiting chained GitHub Actions workflows and default preview build triggers on platforms like Vercel and Netlify rather than relying on GitHub&\#x27;s blocked pull\_request\_target trigger. In Gemini CLI, an end-to-end test workflow checked out untrusted fork code alongside the project&\#x27;s GEMINI\_API\_KEY, resulting in the secret being bundled into an encrypted public artifact. While researchers confirmed that payloads exfiltrated encrypted data to third-party endpoints, independent confirmation of successfully decrypted or abused secrets remains unverified.

rss · The Hacker News · Dec 21, 12:21

**「Background」** GitHub introduced automated restrictions on December 2 to block the risky pull\_request\_target trigger by default, and platforms like Netlify and Vercel offer controls to gate external pull request deployments behind manual approval. However, automated workflows that chain triggers like workflow\_run or execute custom install and build scripts on untrusted forks can still access sensitive tokens if maintainers retain older configurations or weak default permissions.

**「Impact」** Maintainers whose repositories executed external pull request builds between Friday and yesterday must treat accessible secrets—such as API keys, deployment tokens, and cloud credentials—as exposed and rotate them immediately. Teams should also audit preview configurations to enforce manual approvals on fork builds and ensure workflows checking out untrusted fork code do not have access to privileged repository secrets.

**Tags**: `#ci/cd security`, `#software supply chain`, `#github actions`, `#open source security`

---

<a id="item-tech-news-9"></a>
### [OpenAI Voyager Program and GPT-Ada Launch in Gated Preview on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock/) ⭐️ 7.0/10

AWS has launched OpenAI&\#x27;s Voyager program in a gated preview for eligible Amazon Bedrock customers, debuting with access to the GPT-Ada model. The program allows pre-notified organizations to test early frontier-level AI capabilities alongside standard AWS tools and governance controls while providing feedback on model safeguards. Participation is restricted to specific applications, with access approval managed directly by OpenAI rather than AWS.

rss · AWS Whats New · Dec 21, 16:06

**「Background」** Horizon&\#x27;s November 18 digest reported that AWS made OpenAI&\#x27;s GPT-6.2 Astra and Sol models generally available on Amazon Bedrock. OpenAI introduced the Voyager early-access program alongside GPT-Ada to provide select enterprise and research organizations with pre-release access to frontier models before broader deployment.

**「Impact」** Selected enterprise customers can evaluate OpenAI&\#x27;s GPT-Ada within their existing Amazon Bedrock deployment workflows and security controls, though new access remains blocked for organizations that have not already received notification from OpenAI.

<details><summary>References</summary>
<ul>
<li>Introducing OpenAI Voyager | OpenAI</li>
<li>OpenAI unveils powerful new model GPT-Ada for math, chip and game design — but only available to selected enterprises in new Voyager program | VentureBeat</li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/11/openai-gpt-6-2-astra-sol-amazon-bedrock/">2026-11-18 — OpenAI GPT-6.2 Astra and Sol Are Generally Available on Amazon Bedrock</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#OpenAI`, `#AWS Bedrock`, `#cloud computing`

---

<a id="item-tech-news-10"></a>
### [OpenAI&\#x27;s Daybreak Red: GPT-6.2 Cyber Launches on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-cyber-6-2-amazon-bedrock/) ⭐️ 7.0/10

Eligible AWS customers can now access OpenAI&\#x27;s Daybreak Red: GPT-6.2 Cyber model on Amazon Bedrock in supported regions. Tailored for cyber defense workflows like vulnerability exploitability assessments and binary reverse engineering, the model enforces defined scope limits during testing and outperformed GPT-6 Cyber on the ExploitGym benchmark in OpenAI&\#x27;s November preview. Inference runs with chip-level zero-operator access and supports Private Safety Processing in preview, allowing retained safety review data to remain in customer-owned S3 buckets encrypted with customer AWS KMS keys without human inspection by AWS or OpenAI. Usage requires applying for and receiving approval through OpenAI&\#x27;s Daybreak access program alongside AWS account team coordination.

rss · AWS Whats New · Dec 21, 16:00

**「Background」** OpenAI established the Daybreak initiative to provide vetted cybersecurity professionals with governed access to frontier AI models for offensive and defensive tasks, including exploit discovery and binary reverse engineering. The prior iteration, GPT-6 Cyber, was deployed by defenders such as Mozilla to identify and triage software vulnerabilities.

**「Impact」** Defenders seeking to run GPT-6.2 Cyber on Amazon Bedrock must first obtain access approval through OpenAI&\#x27;s Daybreak program before coordinating with their AWS account team to enable the model.

<details><summary>References</summary>
<ul>
<li>Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak | OpenAI</li>
<li>Daybreak: Frontier Intelligence for Cyber Defense | OpenAI</li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#cybersecurity`, `#Amazon Bedrock`, `#OpenAI`, `#cloud computing`

---