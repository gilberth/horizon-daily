---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 131 items, 7 important content pieces were selected

---

**Technology News**
1. [Amazon S3 Tables adds PutRows API for direct streaming into Apache Iceberg](#item-tech-news-1) ⭐️ 7.5/10
2. [Microsoft Tests Perception Multi-Agent Playbook to Defend Against ARTEX Attacks](#item-tech-news-2) ⭐️ 7.0/10
3. [Critical RubyGems Flaw Allowed Remote Code Execution via Upload Metadata](#item-tech-news-3) ⭐️ 7.0/10
4. [Critical Erlang/OTP TLS Flaw Enables Server Impersonation and Traffic Interception](#item-tech-news-4) ⭐️ 7.0/10
5. [Amazon OpenSearch Service Adds Trillion-Scale Vector Search with Tiered Storage](#item-tech-news-5) ⭐️ 7.0/10
6. [Amazon S3 Adds GetPart API to Read In-Progress Multipart Uploads](#item-tech-news-6) ⭐️ 7.0/10
7. [AWS Launches Gated Preview of Amazon EC2 at the Edge](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Amazon S3 Tables adds PutRows API for direct streaming into Apache Iceberg](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/) ⭐️ 7.5/10

Amazon S3 Tables has introduced the PutRows API, allowing producers to stream data directly into Apache Iceberg tables without managing dedicated ingestion infrastructure. The API accepts rows in JSON or Avro OCF format, validates them against the target schema, writes them as Parquet files, and performs automatic file compaction. Multiple producers can write concurrently without coordination, and ingested rows become queryable across engines like Amazon Athena, Amazon Redshift, Apache Spark, and DuckDB within approximately one minute.

rss · AWS Whats New · Nov 29, 17:00

**「Background」** Streaming data into Apache Iceberg tables traditionally requires managing ingestion infrastructure to micro-batch incoming records, convert data into columnar formats, and run background compaction jobs to clean up small files.

**「Impact」** Data teams streaming near real-time logs, IoT events, or clickstream records can retire custom micro-batching compute, format conversion, and compaction pipelines in favor of a direct managed API call.

**Tags**: `#Apache Iceberg`, `#Amazon S3`, `#Data Engineering`, `#Streaming Data`, `#Cloud Infrastructure`

---

<a id="item-tech-news-2"></a>
### [Microsoft Tests Perception Multi-Agent Playbook to Defend Against ARTEX Attacks](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/) ⭐️ 7.0/10

Microsoft evaluated its multi-agent security platform, Microsoft Perception, by running its &quot;Protect against a threat&quot; playbook against threat reports covering the autonomous penetration-testing tool ARTEX in an enterprise simulation environment. Given threat intelligence articles from Microsoft Defender and Wiz Research as inputs, four specialized agents—Threat Intelligence, Recon, Detection Authoring, and Posture Prioritization—automatically parsed campaign indicators, assessed tenant exposure, and generated tailored detection rules alongside prioritized configuration remediations. Across the two test scenarios, the system mapped out 11 to 12 MITRE ATT&amp;CK techniques each and proposed 8 to 9 behavioral detections, though Microsoft noted detections still require review and exposure checks relied solely on static configuration data rather than live exploit validation.

rss · Microsoft Security Blog · Nov 29, 18:15

**「Background」** ARTEX emerged as an open-source autonomous penetration testing framework where planner and worker AI agents automate scanning, exploitation, and post-exploitation tools at machine speed. Threat actors, including the financially motivated group Storm-3358, quickly weaponized the tool to target public-facing web applications and APIs.

**「Impact」** Security teams using Microsoft Perception can automatically turn raw threat intelligence reports into hunting queries and posture fix shortlists, but analysts still must manually validate generated detection rules and static configuration findings before deploying them to production.

**Tags**: `#artificial intelligence`, `#cybersecurity`, `#autonomous agents`, `#threat intelligence`

---

<a id="item-tech-news-3"></a>
### [Critical RubyGems Flaw Allowed Remote Code Execution via Upload Metadata](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html) ⭐️ 7.0/10

RubyGems.org patched a 9.0 CVSS vulnerability tracked as GHSA-7h7w-m82c-x2xg that allowed any account with a push-capable API key to execute code on gem upload workers. The issue stemmed from schema validation ignoring the \`\!ruby/regexp\` YAML tag in uploaded gemspec metadata, which Psych parsed and compiled before ownership checks were performed. In maintainer testing on Ruby 4.0.9, compiling attacker-controlled expressions chained with an unpatched regexp memory corruption bug to achieve remote code execution. A review found no direct evidence of exploitation among 29,100 gems uploaded between October 5 and November 4, though older attempts could not be ruled out due to log retention limits.

rss · The Hacker News · Nov 30, 10:43

**「Background」** Gems submitted to RubyGems.org package their specifications as YAML metadata, which is deserialized and checked prior to verifying package ownership. Separately, the Ruby core project issued security releases on November 18 addressing seven regexp compiler and string case conversion memory corruption flaws across supported runtime branches.

**「Impact」** Hosted RubyGems.org users require no action, but operators self-hosting the RubyGems.org software must deploy code containing the November 4 validation fix, and Ruby administrators should upgrade to Ruby versions 4.0.10, 3.4.13, or 3.3.14 to resolve the underlying regexp memory corruption flaws.

**Tags**: `#security vulnerabilities`, `#rubygems`, `#software supply chain`, `#remote code execution`

---

<a id="item-tech-news-4"></a>
### [Critical Erlang/OTP TLS Flaw Enables Server Impersonation and Traffic Interception](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html) ⭐️ 7.0/10

A critical vulnerability tracked as CVE-2026-124286 with a CVSS score of 9.1 affects Erlang/OTP TLS client implementations across OTP versions 17.0 and later and ssl versions 5.3.4 and later. When completing a TLS 1.2 handshake, an affected client configured for full server authentication incorrectly accepts connections without requiring a digital certificate if a malicious server omits the Certificate message and delivers an unsigned ServerKeyExchange message. Patches are available in Erlang/OTP versions 29.0.3, 28.5.0.9, and 27.3.4.14, as well as ssl versions 11.7.3, 11.6.0.8, and 11.2.12.10.

rss · The Hacker News · Nov 30, 05:46

**「TLS 1.2 Authentication and Erlang/OTP History」** In standard authenticated TLS 1.2 handshakes using cipher suites such as ECDHE\_RSA, a server must provide a digital certificate and a digitally signed ServerKeyExchange message to authenticate its identity before completing key exchange. While Erlang/OTP has addressed multiple critical vulnerabilities over the past year—including the actively exploited CVE-2025-32433—flaws that bypass server identity validation allow adversary-in-the-middle attackers to intercept and modify client traffic.

**「Impact」** Adversary-in-the-middle attackers can impersonate legitimate TLS servers and decrypt or alter traffic; operators unable to upgrade immediately must restrict clients to TLS 1.3 to mitigate the flaw.

**Tags**: `#security`, `#erlang`, `#cryptography`, `#tls`

---

<a id="item-tech-news-5"></a>
### [Amazon OpenSearch Service Adds Trillion-Scale Vector Search with Tiered Storage](https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/) ⭐️ 7.0/10

Amazon OpenSearch Service now supports trillion-scale vector search in a single domain for OpenSearch 3.9 and above, reporting sub-25 ms p90 latencies for hot-tier data and recall above 90%. The new cost-optimized tiered vector storage uses half-precision floats, 1-bit compact codes with rescoring, memory-optimized partial index loading, and GPU-accelerated ingestion, which AWS claims reduces per-vector storage costs by over 40x compared to default settings. The capability is available on writable warm OI2 instances across 12 AWS regions in North America, Europe, and Asia Pacific.

rss · AWS Whats New · Nov 29, 20:18

**「Background」** Amazon OpenSearch Service relies on multi-tier storage architectures to balance search performance and costs by keeping active data in high-performance hot storage while offloading older data to lower-cost tiers. In late 2025, AWS introduced the storage-optimized OI2 instance family, designed to provide compute, memory, and up to 22.5 TB of storage for data-intensive search workloads.

**「Impact」** Workloads managing massive corpora from autonomous agents and retrieval-augmented generation can scale beyond billions of vectors on a single cluster without pruning historical data, provided clusters run OpenSearch 3.9 on OI2 instances in supported regions.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/opensearch-service/latest/developerguide/multi-tier-storage.html">Multi-tier storage for Amazon OpenSearch Service</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-opensearch-service-oi2-instances/">Amazon OpenSearch Service announces new OI2 instances</a></li>

</ul>
</details>

**Tags**: `#vector search`, `#Amazon OpenSearch Service`, `#AI infrastructure`, `#search engines`, `#data systems`

---

<a id="item-tech-news-6"></a>
### [Amazon S3 Adds GetPart API to Read In-Progress Multipart Uploads](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/) ⭐️ 7.0/10

Amazon S3 now allows applications to read individual parts of an in-progress multipart upload before the entire object finishes uploading. Through the new GetPart API, callers can retrieve an entire part or a specific byte range within a part during or after the upload. The feature is available for general purpose buckets across all AWS Regions alongside a new s3:MultipartUpload:PartUploaded event notification that signals when a part is ready.

rss · AWS Whats New · Nov 29, 17:00

**「Multipart Upload Architecture」** Amazon S3 multipart uploads allow large objects to be uploaded as smaller, independent chunks using operations like UploadPart. Previously, these parts were only assembled into an accessible object after completing the entire upload via the CompleteMultipartUpload operation, preventing downstream consumers from reading any data while an upload was still in progress.

**「Impact」** Data pipelines—such as media transcoding, ingestion, and analytics—can now process uploaded chunks in parallel with ongoing uploads rather than waiting for the entire object to finalize, requiring updates to the latest AWS CLI or SDK versions to adopt the GetPart API.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/AmazonS3/latest/API/API_CompleteMultipartUpload.html">CompleteMultipartUpload - Amazon S3</a></li>

</ul>
</details>

**Tags**: `#Amazon S3`, `#Cloud Storage`, `#Data Pipelines`, `#AWS`, `#APIs`

---

<a id="item-tech-news-7"></a>
### [AWS Launches Gated Preview of Amazon EC2 at the Edge](https://aws.amazon.com/about-aws/whats-new/2026/11/announces-amazon-ec2-at-the-edge-preview/) ⭐️ 7.0/10

AWS has launched a gated preview of Amazon EC2 at the edge, allowing customers to deploy virtual edge networks and packet-optimized M8iden-edge instances directly at AWS network edge locations. The service supports BGP dynamic routing, ECMP load balancing, and sub-second failover via Bidirectional Forwarding Detection \(BFD\) over a dual-network architecture connecting back to core AWS services. Access is currently limited to four preview locations: Virginia, San Francisco, Dublin, and Singapore.

rss · AWS Whats New · Nov 29, 16:00

**「Background」** Organizations running high-throughput edge workloads, such as content delivery, real-time communications, and virtualized network security, have traditionally relied on self-managed colocation points of presence and dedicated peering hardware to minimize latency. Managing these environments requires negotiating third-party colocation contracts, handling physical hardware refresh cycles, and maintaining bare-metal networking gear.

**「Impact」** Organizations running content delivery, real-time communications, network security, or virtualized telco/5G functions can deploy routing and security appliances directly onto managed EC2 infrastructure at the edge, eliminating the need to maintain self-managed colocation facilities and physical edge hardware.

**Tags**: `#AWS`, `#Amazon EC2`, `#Edge Computing`, `#Cloud Infrastructure`, `#Computer Systems`

---