---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 9 items, 5 important content pieces were selected

---

**Technology News**
1. [Cacti Flaw Allows Unauthenticated Admin Account Creation on Specific Nginx Setups](#item-tech-news-1) ⭐️ 7.0/10
2. [Intruder Breaches Mistral AI Vibe Sandboxes, Threatening Customer Code and Credentials](#item-tech-news-2) ⭐️ 7.0/10
3. [Apache ActiveMQ Fixes Critical Remote Code Execution Vulnerability in WebSocket Connectors](#item-tech-news-3) ⭐️ 7.0/10
4. [Halo Pulls Hosted PSA Platform Offline Following Public Unauthenticated RCE Exploit](#item-tech-news-4) ⭐️ 7.0/10
5. [Vim Patches High-Severity Modeline Code Execution Flaw CVE-2026-160591](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cacti Flaw Allows Unauthenticated Admin Account Creation on Specific Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

A critical authentication bypass flaw in Cacti network monitoring versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create permanent administrator accounts. The vulnerability, tracked as GHSA-qpc4-4j9q-wc9g with a CVSS score of up to 9.8, occurs when Nginx passes requests to PHP-FPM without checking if the requested file exists, tricking Cacti into running administrative scripts while treating the request as an exempted page such as logout.php. Public proof-of-concept code is available, and no patched release has been issued yet.

rss · The Hacker News · Dec 28, 05:46

**「Background」** Cacti bypasses login authentication checks for a limited set of pages by evaluating the file name at the end of the request path, a mechanism introduced after fixing cross-site scripting flaw CVE-2018-10059. When web servers fail to verify that the target path corresponds to a real file, appended paths like /cacti/user\_admin.php/logout.php/ cause the web server to execute user\_admin.php while Cacti assumes logout.php was requested.

**「Impact」** Administrators running Cacti on Nginx must immediately restrict web interface access and apply mitigations—such as adding a file-existence check in Nginx or setting cgi.fix\_pathinfo=0 in PHP-FPM—while auditing user accounts and SNMP community strings for unauthorized tampering.

**Tags**: `#Security Vulnerability`, `#Cacti`, `#Nginx`, `#Network Monitoring`

---

<a id="item-tech-news-2"></a>
### [Intruder Breaches Mistral AI Vibe Sandboxes, Threatening Customer Code and Credentials](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html) ⭐️ 7.0/10

Mistral AI disclosed to affected customers that an unidentified intruder accessed temporary Vibe cloud sandboxes active on November 3 and 4. These isolated environments, used by Vibe Code and Vibe Work, may have exposed customer source code cloned from GitHub, uploaded files, session histories, and credentials. Mistral stated it contained the intrusion within hours and revoked system credentials, but it cannot confirm what data was copied or whether customer secrets and GitHub tokens were accessed.

rss · The Hacker News · Dec 28, 04:34

**「Background」** Mistral AI&\#x27;s Vibe platform uses isolated, temporary cloud sandboxes to execute coding tasks via Vibe Code and office workloads via Vibe Work. To perform automated development workflows, these sandboxes integrate GitHub tokens that allow the assistant to clone repositories, inspect files, and push commits within user-permitted boundaries.

**「Impact」** Affected customers must audit tasks executed on November 3 and 4, revoke any potentially exposed API keys or credentials at the issuing services, and review Mistral GitHub App authorizations.

**Tags**: `#Artificial Intelligence`, `#Cybersecurity`, `#Mistral AI`, `#Cloud Security`

---

<a id="item-tech-news-3"></a>
### [Apache ActiveMQ Fixes Critical Remote Code Execution Vulnerability in WebSocket Connectors](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html) ⭐️ 7.0/10

The Apache Software Foundation released Apache ActiveMQ Classic versions 5.19.13 and 6.4.1 to fix CVE-2026-149118, a critical unauthenticated remote code execution vulnerability affecting versions 5.14.0 through 5.19.12 and 6.0.0 through 6.4.0. The vulnerability allows an attacker to send a crafted connection request that forces the broker to load attacker-controlled configuration with broker process privileges before performing authentication checks. Exploitation requires an active and network-reachable WS or WSS connector.

rss · The Hacker News · Dec 28, 04:16

**「Background」** While standard configurations in versions 5.19.12 and 6.4.0 keep WebSocket transport commented out by default, earlier versions such as 5.19.6 and 6.2.5 shipped with the connector enabled on port 61614 across all interfaces. Deployments that preserved their configuration files across subsequent broker upgrades may therefore still have active WebSocket listeners exposed to attackers.

**「Impact」** Administrators running vulnerable ActiveMQ versions must upgrade to 5.19.13 or 6.4.1, or temporarily eliminate exposure by disabling unneeded WS and WSS connectors or restricting network access to the connector port.

**Tags**: `#apache-activemq`, `#vulnerability`, `#remote-code-execution`, `#network-security`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Halo Pulls Hosted PSA Platform Offline Following Public Unauthenticated RCE Exploit](https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html) ⭐️ 7.0/10

Halo Service Solutions took all hosted instances of its HaloPSA platform offline globally at 22:37 UTC after security researcher Sean Bales published a working proof-of-concept exploit chain called Halo2Shell. The chain exploits unauthenticated SQL injection flaws in endpoints such as /api/tickets and /api/kbarticle/vote, enabling attackers to register administrative API applications, write malicious files, and execute code via the bundled wkhtmltoimage binary. Halo kept cloud services down while developing patches for the primary flaw and newly surfaced critical vulnerabilities, planning to disable unauthenticated access when services resume. As of publication, no fixed self-hosted software release was available, though neither the vendor nor Huntress had observed active exploitation.

rss · The Hacker News · Dec 28, 03:49

**「Background」** HaloPSA is a central platform used by managed service providers \(MSPs\) and internal IT departments to handle billing, support ticketing, and client workflows. Because deployments frequently store administrative credentials and connect directly to remote monitoring and management \(RMM\) tools, a compromise can grant lateral access across client infrastructure.

**「Impact」** Administrators managing self-hosted HaloPSA instances must immediately block external POST requests to /api/tickets and /api/kbarticle/vote at their firewall or shut servers down until patched builds arrive, followed by audits for unauthorized API applications, password resets, and suspicious child processes spawned by wkhtmltoimage.

**Tags**: `#cybersecurity`, `#vulnerability`, `#remote code execution`, `#HaloPSA`

---

<a id="item-tech-news-5"></a>
### [Vim Patches High-Severity Modeline Code Execution Flaw CVE-2026-160591](https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html) ⭐️ 7.0/10

The Vim project released patch 9.2.1608 to address CVE-2026-160591, a high-severity \(CVSS 8.5\) vulnerability that allows arbitrary command execution when opening a crafted text file in terminal Vim on Unix-like systems. The flaw bypasses the default &\#x27;modelinestrict&\#x27; protections by allowing modelines or sandboxed tags files to redefine terminal key codes. When the terminal responds to automatic queries such as cursor position or focus changes, vulnerable versions interpret the response bytes as typed commands.

rss · The Hacker News · Dec 28, 03:04

**「Modeline and Sandbox Security in Vim」** Modelines allow text files to set editor options on opening, but Vim restricts them using a strict whitelist and an isolated sandbox to prevent malicious configuration changes. Security boundaries around modelines have repeatedly faced bypasses, including a code execution flaw resolved in patch 9.2.0276 earlier in the year and a widely noted vulnerability in 2019 that affected both Vim and Neovim.

**「Impact」** Users of terminal Vim versions prior to 9.2.1608 on Unix-like systems risk arbitrary code execution under their user privileges simply by opening untrusted text or tags files, requiring an immediate update to patch 9.2.1608 or later \(such as the cumulative 9.2.1611 release\).

**Tags**: `#vim`, `#vulnerability`, `#cybersecurity`, `#software engineering`

---