---
layout: default
title: "Horizon Summary: 2027-01-02 (EN)"
date: 2027-01-02
lang: en
---

> From 26 items, 1 important content pieces were selected

---

**Technology News**
1. [New d0wnp0ur Exploit Kit Targets Vulnerable iOS 27 Devices via Safari](#item-tech-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [New d0wnp0ur Exploit Kit Targets Vulnerable iOS 27 Devices via Safari](https://thehackernews.com/2027/01/new-d0wnp0ur-exploit-kit-targets-ios-27.html) ⭐️ 7.0/10

Security researchers at iVerify and Report URI have discovered d0wnp0ur, an in-the-wild exploit kit actively targeting Apple devices running iOS 27.0 through 27.2.1 without requiring user interaction. The kit chains an out-of-bounds write flaw in WebKit&\#x27;s JavaScriptCore \(CVE-2026-132519\) with a Web Content sandbox escape \(CVE-2026-113897\) to access files outside Safari&\#x27;s sandbox. Threat actors weaponized the vulnerability roughly 14 hours after a public proof-of-concept was released and are testing the exploit on visitors to compromised websites. While the payload delivery remains unstable and frequently fails to complete data theft, researchers confirmed that minor code adjustments enable the extraction of Safari cookies, browsing history, and other sensitive device data.

rss · The Hacker News · Jan 2, 01:52

**「Background」** Browser-based exploit kits targeting iOS typically chain memory-corruption vulnerabilities to achieve remote code execution in WebKit before escaping the Web Content sandbox to harvest sensitive device data. Horizon&\#x27;s December 30 digest reported on campaigns using DarkSword-derived kits on malicious websites to infect thousands of iPhones and exfiltrate iCloud Keychain credentials, messages, and notes. The d0wnp0ur toolkit incorporates components from DarkSword alongside newly published exploits for CVE-2026-132519 and the CVE-2026-113897 sandbox escape patched in recent iOS releases.

**「Impact」** Users running iOS and iPadOS versions between 27.0 and 27.2.1 face unauthorized data exfiltration when visiting compromised websites, requiring an immediate update to iOS 27.3 or iPadOS 27.3 to mitigate the underlying WebKit flaws.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html">2026-12-30 — P7 iOS Malware Uses Steganography in Brand Logos for Command-and-Control</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#ios`, `#webkit`, `#vulnerabilities`, `#exploit kit`

---