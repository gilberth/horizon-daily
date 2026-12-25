---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 14 items, 5 important content pieces were selected

---

**Technology News**
1. [Google Researchers Discover Backdoor in Debian and Ubuntu Anacron Package](#item-tech-news-1) ⭐️ 8.0/10
2. [PaperCut Warns of AI-Assisted Zero-Day Attacks on NG and MF Servers](#item-tech-news-2) ⭐️ 7.0/10
3. [Three wolfSSL Mutual TLS Bypasses Patched Across Releases Without Assigned CVEs](#item-tech-news-3) ⭐️ 7.0/10
4. [Apple Patches iOS Certificate Flaw Enabling Zero-Click AirDrop Delivery](#item-tech-news-4) ⭐️ 7.0/10
5. [Leaked Adoptium CI Key Signs Altered Temurin 17 Marketplace Download URL](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Researchers Discover Backdoor in Debian and Ubuntu Anacron Package](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html) ⭐️ 8.0/10

Google security researchers uncovered a root-execution backdoor in Debian&\#x27;s anacron package, tracked as CVE-2026-159651 with a CVSS score of 7.0. The malicious modification affects anacron versions 2.3-46 through 2.3-53, including version 2.3-50ubuntu1 in Ubuntu 26.10, before being reverted in version 2.3-53.1. The implant executes an exact 4 KB payload from /tmp matching a hardcoded SHA-256 hash as root via anacron&\#x27;s mailer command functionality, though the specific payload content remains unknown.

rss · The Hacker News · Dec 25, 05:46

**「Background」** Anacron is a standard Linux utility that schedules and runs periodic tasks, even if a machine was powered off during the configured execution window. The vulnerability stems from a December 16, 2025 commit to readtab.c that ostensibly added hash verification for anacron files while concealing the backdoor trigger and modifying main.c to suppress logging.

**「Impact」** Systems running Debian or Ubuntu 26.10 with affected anacron versions must upgrade to version 2.3-53.1 or later to remove the dormant privilege-escalation path.

**Tags**: `#security`, `#linux`, `#debian`, `#open-source`, `#supply-chain-security`

---

<a id="item-tech-news-2"></a>
### [PaperCut Warns of AI-Assisted Zero-Day Attacks on NG and MF Servers](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/) ⭐️ 7.0/10

PaperCut has warned that threat actors are actively targeting internet-facing PaperCut NG and MF print management servers using multi-step, AI-generated exploit chains. Security updates are scheduled for release on December 28, 2026, across versions 26.0.8 and 25.0.15, while PaperCut stated backporting fixes to version 24 or earlier is not technically feasible. The company has not yet disclosed specific CVE identifiers or technical details of the flaws, but confirmed that cloud products such as PaperCut Hive and Pocket remain unaffected.

rss · BleepingComputer · Dec 24, 13:02

**「Prior AI-Driven PaperCut Campaigns」** This campaign marks the second major AI-assisted exploitation wave against PaperCut NG and MF in recent months. In September 2026, GreyNoise revealed that suspected Russian-speaking attackers used hundreds of AI agents to exploit CVE-2026-81578 and CVE-2026-82078, compromising at least 440 instances across 48 countries.

**「Impact」** Administrators must block public internet access to affected servers—including through reverse proxies—check for signs of compromise such as unexpected administrator accounts or edited logs, and prepare to upgrade immediately upon patch release.

**Tags**: `#cybersecurity`, `#zero-day`, `#artificial intelligence`, `#vulnerability exploitation`, `#enterprise software`

---

<a id="item-tech-news-3"></a>
### [Three wolfSSL Mutual TLS Bypasses Patched Across Releases Without Assigned CVEs](https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html) ⭐️ 7.0/10

Security researcher Abhinav Agarwal disclosed three authentication bypass vulnerabilities in wolfSSL that allowed unauthorized clients to pass mutual TLS verification in an nginx 1.28.1 test setup. Two flaws—allowing certificates from the server&\#x27;s own chain to serve as trusted issuers and accepting unverified client identities during TLS 1.3 session resumption—were resolved in wolfSSL 5.9.4. The third flaw, which persisted client-supplied certificate authorities across subsequent requests in the same worker process, was resolved in wolfSSL 5.9.6. None of the three flaws received a dedicated CVE identifier or advisory from wolfSSL, meaning vulnerability scanners tracking CVE feeds do not flag them.

rss · The Hacker News · Dec 25, 09:15

**「Background」** wolfSSL is a lightweight TLS library often used in embedded devices and servers as an alternative to OpenSSL, supporting mutual TLS to authenticate connecting clients against a trusted set of issuers. In nginx, client certificate verification via the ssl\_verify\_client directive is disabled by default and requires building the server against wolfSSL rather than standard OpenSSL.

**「Impact」** Administrators relying on automated CVE monitoring cannot detect exposure to these bypasses and must manually identify wolfSSL deployments enforcing client certificates, upgrade to version 5.9.6 or later, and restart services to terminate existing worker processes.

**Tags**: `#cybersecurity`, `#vulnerability`, `#wolfssl`, `#tls`, `#software security`

---

<a id="item-tech-news-4"></a>
### [Apple Patches iOS Certificate Flaw Enabling Zero-Click AirDrop Delivery](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html) ⭐️ 7.0/10

Apple released updates including iOS 27.3.1 to patch CVE-2026-114015, a certificate validation flaw in Apple&\#x27;s custom build of BoringSSL that allowed nearby attackers to impersonate an iPhone owner over AirDrop. Security firm Calif demonstrated that a broken leaf certificate paired with an owner&\#x27;s genuine certificate and validation record bypassed TLS identity checks, causing iPhones set to Contacts Only to accept and automatically open a PDF without user interaction. The fix ensures certificate parsing failures trigger a fatal TLS alert, though Calif&\#x27;s subsequent full-device takeover claims remain withheld and unverified.

rss · The Hacker News · Dec 25, 06:53

**「Background」** AirDrop typically displays an acceptance prompt for incoming transfers from contacts, but automatically accepts files transferred between devices authenticated under the same Apple Account. Impersonating an owner did not require their private key, as an owner&\#x27;s certificate and signed validation record can be silently collected during standard AirDrop discovery by any saved contact.

**「Impact」** Users must update all devices tied to the same Apple Account to iOS 27.3.1 or corresponding releases such as iOS 18.7.13, or set AirDrop to Receiving Off, as stolen sharingd RSA credentials can still achieve automatic file acceptance on unpatched devices.

**Tags**: `#iOS Security`, `#AirDrop`, `#Vulnerability Analysis`, `#Mobile Security`, `#Authentication`

---

<a id="item-tech-news-5"></a>
### [Leaked Adoptium CI Key Signs Altered Temurin 17 Marketplace Download URL](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html) ⭐️ 7.0/10

Eclipse Adoptium suffered a security breach where compromised bot accounts leaked CI secrets into public GitHub logs and used a stolen marketplace signing key to alter the download URL for Temurin JDK 17.0.21.1+2 on Linux x64 for just over four minutes. The modified listing pointed to an external host at 93ymtz.dnslog\[.\]cn before being reverted, but retained the official archive filename and SHA-256 checksum, and researchers found no release binaries altered. In response, Adoptium rotated affected credentials and took its download API offline to verify build and release systems, leaving downstream workflows without a stated restoration timeline.

rss · The Hacker News · Dec 25, 06:09

**「Background」** Eclipse Adoptium produces Eclipse Temurin, an OpenJDK distribution widely deployed across production Java infrastructure. The project uses a dedicated marketplace signing key to validate catalog entries served via api.adoptium.net, keeping it separate from the GPG keys used to sign actual release binaries.

**「Impact」** Downstream CI workflows and automated installers that resolve Temurin through api.adoptium.net—such as GitHub Actions&\#x27; setup-java action—are failing due to the ongoing API outage.

**Tags**: `#supply chain security`, `#eclipse adoptium`, `#java`, `#devops`

---