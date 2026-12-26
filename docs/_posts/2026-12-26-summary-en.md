---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 9 items, 2 important content pieces were selected

---

**Technology News**
1. [Google Uncovers Year-Old Anacron Backdoor in Debian, Ubuntu, and Kali Linux](#item-tech-news-1) ⭐️ 8.0/10
2. [Adminer 6.3.4 Fixes Pre-Auth RCE, but Official Docker Image Remains Unpatched](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Uncovers Year-Old Anacron Backdoor in Debian, Ubuntu, and Kali Linux](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/) ⭐️ 8.0/10

Google security researchers discovered a year-old backdoor planted in Debian&\#x27;s Anacron package that impacts major distributions including Debian, Ubuntu, and Kali Linux. The vulnerability allows local threat actors with limited privileges on an affected system to escalate their access to root. Because the component has remained compromised for approximately a year, systems relying on upstream Debian Anacron builds are exposed until patched.

rss · BleepingComputer · Dec 25, 15:21

**「Background」** Anacron is a standard Linux utility used to execute periodic scheduled tasks on systems that do not run continuously, typically running with elevated permissions to perform maintenance jobs.

**「Impact」** System administrators managing Debian, Ubuntu 26.10, and Kali Linux systems must inspect their installations for affected Anacron versions \(2.3-46 through 2.3-53\) and apply updated packages to prevent local users from escalating privileges to root.

<details><summary>References</summary>
<ul>
<li>CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu) | Tenable®</li>
<li>Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux</li>
<li>Anacron Backdoor CVE-2026-159651: Check Debian, Ubuntu and Kali | ComputingForGeeks</li>

</ul>
</details>

**Tags**: `#linux`, `#security`, `#vulnerability`, `#open source`, `#privilege escalation`

---

<a id="item-tech-news-2"></a>
### [Adminer 6.3.4 Fixes Pre-Auth RCE, but Official Docker Image Remains Unpatched](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html) ⭐️ 7.0/10

Adminer has released version 6.3.4 to resolve a critical CVSS 9.8 pre-authentication remote code execution vulnerability affecting all versions up through 6.3.3. The flaw allows unauthenticated remote attackers to trigger arbitrary code execution via a NUL-byte injection in the database name parameter when connecting through the pdo\_pgsql driver. Despite the availability of the upstream fix, the official Docker Hub image&\#x27;s latest tag remained pointed to the vulnerable 6.3.2 release at publication time.

rss · The Hacker News · Dec 25, 15:53

**「Background」** Adminer initiates a connection to a user-supplied database server prior to validating login credentials, leaving the connection phase exposed to pre-authentication inputs. Although Adminer 6.3.1 introduced NUL-byte validation for the standard pgsql driver, the shared PDO implementation lacked this check, allowing attackers to force the PDO path via request parameters.

**「Impact」** Administrators must upgrade deployed standalone PHP installations to version 6.3.4 or restrict network access to the login page, as standard \`docker pull\` commands will not protect containerized environments until the official image tags are rebuilt.

**Tags**: `#vulnerability`, `#remote code execution`, `#docker`, `#adminer`, `#security`

---