# Monthly Security News Summary: 2026-11

This cyber intelligence report aggregates critical, filtered news from a curated list of trusted security websites and publications.

## Executive Summary
This section provides a high-level overview of high-priority cybersecurity news matching our target monitoring criteria.

| Metric | Value |
| :--- | :--- |
| **Total News** | 204 |
| **The Hacker News** | 103 |
| **BleepingComputer** | 68 |
| **CISA Advisories** | 15 |
| **Dark Reading** | 15 |
| **Krebs on Security** | 3 |
| **Severity: Critical** | 13 |
| **Severity: High** | 39 |
| **Severity: Medium** | 151 |
| **Severity: Low** | 1 |
| **Top Mentioned Indicators** | exploit, critical, malware |

## Security News Findings
The following selection covers the security news matching our monitoring criteria.

---
### Hackers exploit critical WordPress WP Rocket flaw to breach sites

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-30 16:20:14Z | *Severity:* **Medium**

**Introduction:** Hackers are actively exploiting a critical flaw, tracked as CVE-2026-125812, in the WP Rocket caching plugin that allows executing arbitrary PHP code on WordPress sites. [...]...

**CVEs:** CVE-2026-125812

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/)

---
### 'TrojanPony' Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-30 15:48:50Z | *Severity:* **Medium**

**Introduction:** Attackers are threatening the software supply chain via poisoned coding-agent skills and plug-ins, and MopsStealer infections are still spreading...

**Url:** [https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos](https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos)

---
### Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-30 12:23:02Z | *Severity:* **Medium**

**Introduction:** A critical vulnerability in the RabbitMQ message broker allows anyone who can reach the management port to mint privileged access tokens without credentials on deployments that use the management plugin's OAuth2 login. The maintainers disclosed the flaw late last week, and fixed releases 4.4.1 and 4.3.8 have been available since November 16. The flaw is tracked as GHSA-cfvg-5q96-8mhm, with a...

**Url:** [http://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html](http://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)

---
### CISA Adds Two Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-30 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added two new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-61500 Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability CVE-2026-125160 TYPO3 CMS Information Disclosure Vulnerability These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-61500, CVE-2026-125160

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog)

---
### Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-30 10:43:14Z | *Severity:* **Medium**

**Introduction:** RubyGems.org, the central registry for the Ruby community's gems, has fixed a critical flaw that let any account with a push-capable API key feed an attacker-controlled regular expression into the metadata of a gem upload. In local testing, the registry's maintainers chained the flaw with a memory corruption bug in Ruby's regexp compiler and reached remote code execution, they said in an...

**Url:** [http://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html](http://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)

---
### Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-30 08:51:11Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have disclosed details of an Android banking and cryptocurrency malware called Godfather Tech (教父科技) that's designed to impersonate 182 banks across 56 countries and territories and 38 crypto and payment platforms. The findings, detailed by CloudSEK after discovering an exposed folder containing development files, detail a commercial malware offering for remote...

**Url:** [http://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html](http://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html)

---
### Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-30 05:46:07Z | *Severity:* **Medium**

**Introduction:** A critical security flaw has been disclosed in the Erlang/Open Telecom Platform (OTP) TLS client implementation that an attacker could exploit to impersonate a legitimate HTTPS/TLS server and intercept encrypted communication. The vulnerability, tracked as CVE-2026-124286, carries a CVSS score of 9.1 out of 10.0. "An Erlang/OTP TLS client configured with full server authentication completes a...

**CVEs:** CVE-2026-124286

**Url:** [http://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html](http://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

---
### Unpatched Cacti zero-day with public PoC gives remote code execution

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-27 17:06:13Z | *Severity:* **High**

**Introduction:** A zero-day vulnerability in the Cacti network monitoring platform has been publicly disclosed, along with a proof-of-concept exploit that lets unauthenticated attackers execute commands on vulnerable servers. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/)

---
### Malwarebytes Antivirus: Get 50% off during Black Friday 2026

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-27 14:22:06Z | *Severity:* **Medium**

**Introduction:** Malwarebytes' 2026 Black Friday and Cyber Monday sale is now live, offering 50% off security subscriptions for individuals, families, and small businesses, including its antivirus software, VPN, identity theft protection, and personal data removal services. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/malwarebytes-antivirus-get-50-percent-off-during-black-friday-2026/](https://www.bleepingcomputer.com/news/security/malwarebytes-antivirus-get-50-percent-off-during-black-friday-2026/)

---
### CISA Adds Three Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-27 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added three new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-120705 OSGeo GeoServer XML Injection Vulnerability CVE-2026-129243 OSGeo GeoServer Incorrect Authorization Vulnerability&nbsp; CVE-2026-136716 Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability&nbsp; These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-120705, CVE-2026-129243, CVE-2026-136716

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog)

---
### Drupal warns of new site takeover flaw exploited in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-27 10:10:15Z | *Severity:* **Medium**

**Introduction:** The Drupal security team says attackers are exploiting a second critical vulnerability that lets them breach and hijack unpatched websites. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks/](https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks/)

---
### Hackers Trojanize Official Q-Dir and DesktopOK Downloads to Deliver Remote Access Malware

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-27 09:29:30Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have disclosed details of a software supply chain attack that has tampered with Q-Dir and DesktopOK installation files distributed via the official SoftwareOK website. "Evidence indicates that malicious files were generated not only when users downloaded the programs directly from the official download page but also during the update process of previously installed...

**Url:** [http://thehackernews.com/2026/11/hackers-trojanize-official-q-dir-and.html](http://thehackernews.com/2026/11/hackers-trojanize-official-q-dir-and.html)

---
### Switzerland Confirms AI-Assisted Cyberattacks Breached Critical Infrastructure Operators

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-27 06:04:20Z | *Severity:* **Medium**

**Introduction:** Attackers using AI agents have broken into computer systems at Swiss organizations in four of five confirmed attacks, the first such cases in the country, the country's cybersecurity agency said yesterday. Three of the attacks targeted critical infrastructure operators, and two of those succeeded, with no major disruptions reported. The victims have not been named, and it is not known who is...

**Url:** [http://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html](http://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html)

---
### Unpatched Cacti Zero-Day Enables RCE in Just Four HTTP Requests via Guest Access

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-27 05:48:20Z | *Severity:* **High**

**Introduction:** Details have emerged about a new zero-day vulnerability in Cacti, an open-source network monitoring tool, that could be exploited to achieve remote code execution. The proof-of-concept (PoC) exploit, which has yet to be assigned a CVE identifier, has been tracked as 4HTTP2SHELL and 4HTTP2ROOT. "I found a path from a fresh, unauthenticated HTTP session to command execution as the Cacti server...

**Url:** [http://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html](http://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html)

---
### Remus malware steals Gmail messages via fake Google Sheets extension

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-26 15:23:28Z | *Severity:* **High**

**Introduction:** The Remus infostealer is stealing Gmail messages through a stealthy malicious Chrome extension, a capability the malware operators marketed as a zero-day exploit in Google's email service. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/](https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/)

---
### North Korea-Linked PolinRider Poisons Over 7,600 GitHub Repositories to Spread Malware

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-26 15:13:41Z | *Severity:* **Medium**

**Introduction:** The threat actors behind the PolinRider campaign have compromised over 7,600 GitHub repositories, in some cases planting a Python loader capable of delivering next-stage payloads, as evidence emerges that the activity may have started as far back as February 2025. "These are real developers, not throwaway accounts," Apiiro researcher Shmulik Cohen said. "6,541 of the 7,609 repos (86%) belong...

**Url:** [http://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html](http://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)

---
### SYS010 malware abuses browser management to spy on Gmail, Outlook

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-26 11:50:17Z | *Severity:* **Medium**

**Introduction:** A new version of the SYS01 infostealer malware delivered through Meta ads is enrolling browsers into enterprise-style management to force the installation of an extension that steals sensitive data, including Gmail and Outlook emails. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/sys010-malware-abuses-browser-management-to-spy-on-gmail-outlook/](https://www.bleepingcomputer.com/news/security/sys010-malware-abuses-browser-management-to-spy-on-gmail-outlook/)

---
### Most Wanted: The Phishing Kits and Techniques Getting Past Security Controls

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-26 10:57:55Z | *Severity:* **Medium**

**Introduction:** Every phishing attack has to get past email security, web filtering, and safe browsing before it reaches an employee. Some kits manage that far more often than others, and those are the kits that security teams need to know about. At Push Security, we measure this as breakthrough rate: The share of attacks that get past email security, web gateways, and safe browsing to reach the user. How an...

**Url:** [http://thehackernews.com/2026/11/most-wanted-phishing-kits-and.html](http://thehackernews.com/2026/11/most-wanted-phishing-kits-and.html)

---
### Drupal Warns of New Highly Critical Site Takeover Vulnerability Under Active Exploitation

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-26 07:02:34Z | *Severity:* **High**

**Introduction:** Drupal has warned of a new "highly critical" security flaw impacting Drupal core that it said has been exploited in the wild. The vulnerability, tracked as CVE-2026-136716 (CVSS score: N/A), has been described as a case of improper checking for unusual or exceptional conditions. It also relates to CVE-2026-132165 aka Fail2Install in that it addresses remaining vulnerable installation states...

**CVEs:** CVE-2026-136716, CVE-2026-132165

**Url:** [http://thehackernews.com/2026/11/drupal-warns-of-new-highly-critical.html](http://thehackernews.com/2026/11/drupal-warns-of-new-highly-critical.html)

---
### Hackers Exploit 10 Vulnerabilities Across Mitel, Juniper, Vates, and Danfoss Products

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-26 06:44:46Z | *Severity:* **Medium**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Wednesday added 10 security flaws to its Known Exploited Vulnerabilities (KEV) catalog, including five vulnerabilities impacting Mitel MiCollab that were disclosed last week. The Mitel MiCollab vulnerabilities are listed below - CVE-2026-133275 (CVSS score: 5.3) - An arbitrary file upload vulnerability in the Audio, Web and...

**CVEs:** CVE-2026-133275

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-10-vulnerabilities.html](http://thehackernews.com/2026/11/hackers-exploit-10-vulnerabilities.html)

---
### 13 Malicious NuGet Packages Turn Fake .NET Job Assessments Into Malware Delivery Traps

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-26 03:48:52Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have discovered 13 malicious NuGet packages that are designed to target Windows .NET developers under the guise of a fake take-home job assessment. "Most of the packages pose as WinUI 3 and WPF [Windows Presentation Foundation] button controls," Socket security researcher Kush Pandya said in a technical write-up. "In the versions we analyzed, building or running a...

**Url:** [http://thehackernews.com/2026/11/13-malicious-nuget-packages-turn-fake.html](http://thehackernews.com/2026/11/13-malicious-nuget-packages-turn-fake.html)

---
### Palo Alto Networks warns of Fragnesia flaw exploited in PAN-OS attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-25 22:05:09Z | *Severity:* **Medium**

**Introduction:** Threat actors are chaining exploits for the PHP2Shell and Fragnesia vulnerabilities to target Palo Alto Networks devices with management interfaces exposed to the internet. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/palo-alto-networks-warns-of-fragnesia-flaw-exploited-in-pan-os-attacks/](https://www.bleepingcomputer.com/news/security/palo-alto-networks-warns-of-fragnesia-flaw-exploited-in-pan-os-attacks/)

---
### CISA warns of critical unpatched flaw in Danfoss refrigeration controllers

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-25 16:13:40Z | *Severity:* **Medium**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) is warning about a critical vulnerability in Danfoss AK-SM 8xxA Series controllers used by food retailers to manage commercial refrigeration, HVAC, and lighting systems. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-unpatched-flaw-in-danfoss-refrigeration-controllers/](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-unpatched-flaw-in-danfoss-refrigeration-controllers/)

---
### InfraTrust warns of exploited supply chain flaws in network appliances

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-25 15:00:00Z | *Severity:* **Medium**

**Introduction:** Eclypsium's November InfraTrust report warns that most infrastructure security advisories addressing exploited vulnerabilities over the past month involve flaws in third-party software bundled into products rather than code developed by the vendors themselves. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/)

---
### Hackers Exploit Two GeoServer Flaws as Researchers Warn of Unauthenticated RCE Chains

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-25 12:48:54Z | *Severity:* **High**

**Introduction:** Threat actors are actively exploiting two newly patched security flaws in GeoServer, according to watchTowr. The vulnerabilities in question are CVE-2026-120705 and CVE-2026-129243, details of which are below - CVE-2026-120705 (CVSS score: 8.6) - An arbitrary file read vulnerability that could enable an attacker to access local text files readable by the GeoServer process or fetch...

**CVEs:** CVE-2026-120705, CVE-2026-129243

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-two-geoserver-flaws-as.html](http://thehackernews.com/2026/11/hackers-exploit-two-geoserver-flaws-as.html)

---
### CISA Adds 10 Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-25 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added 10 new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2023-25914 Danfoss AK-SM 800A Series Path Traversal Vulnerability CVE-2023-25915 Danfoss AK-SM 800A Series Improper Input Validation Vulnerability&nbsp; CVE-2025-41450 Danfoss AK-SM 800A Series Improper Authentication Vulnerability&nbsp; CVE-2026-103406 Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router OS Command Injection Vulnerability&nbsp; CVE-2026-133275 Mitel MiCollab Unrestricted Upload of File with Dangerous Type Vulnerability&nbsp; CVE-2026-133303 Mitel MiCollab XML Injection Vulnerability&nbsp; CVE-2026-133311 Mitel MiCollab Weak Authentication Vulnerability&nbsp; CVE-2026-133323 Mitel MiCollab OS Command Injection Vulnerability&nbsp; CVE-2026-133324 Mitel MiCollab Not Failing Securely Vulnerability&nbsp; CVE-2026-133469 Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability&nbsp; These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance.&nbsp;...

**CVEs:** CVE-2023-25914, CVE-2023-25915, CVE-2025-41450, CVE-2026-103406, CVE-2026-133275, CVE-2026-133303, CVE-2026-133311, CVE-2026-133323, CVE-2026-133324, CVE-2026-133469

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/25/cisa-adds-10-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/25/cisa-adds-10-known-exploited-vulnerabilities-catalog)

---
### Drupal Fail2Install Exploit Details Emerge as Critical RCE Flaw Faces Active Exploitation

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-25 11:23:26Z | *Severity:* **Critical**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Tuesday added a critical flaw impacting Drupal to its Known Exploited Vulnerabilities (KEV) catalog, requiring federal agencies to apply the fixes by November 27, 2026. The vulnerability, tracked as CVE-2026-132165 aka Fail2Install (CVSS score: 9.8), is a case of remote code execution (RCE) impacting Drupal core. "Drupal Core...

**CVEs:** CVE-2026-132165

**Url:** [http://thehackernews.com/2026/11/drupal-fail2install-exploit-details.html](http://thehackernews.com/2026/11/drupal-fail2install-exploit-details.html)

---
### Hackers now exploit critical Drupal RCE flaw to hijack sites

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-25 10:10:20Z | *Severity:* **High**

**Introduction:** The Drupal security team has confirmed that a critical vulnerability that lets attackers hijack unpatched sites has been actively exploited since at least Thursday. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-now-exploit-critical-drupal-rce-flaw-to-hijack-sites/](https://www.bleepingcomputer.com/news/security/hackers-now-exploit-critical-drupal-rce-flaw-to-hijack-sites/)

---
### Hackers Exploited CVSS 10.0 Hex.pm RCE Flaw to Compromise 6 Package Registry Servers

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-25 09:06:59Z | *Severity:* **Medium**

**Introduction:** An attacker ran operating system commands on Monday on six production servers of Hex.pm, the package registry that Elixir and Erlang developers fetch their dependencies from. The flaw used in the attack had been in the registry's code since February 2016, and the team that maintains the service had every server on a patched build within about 15 minutes of the first malicious request. Checks...

**Url:** [http://thehackernews.com/2026/11/hackers-exploited-cvss-100-hexpm-rce.html](http://thehackernews.com/2026/11/hackers-exploited-cvss-100-hexpm-rce.html)

---
### From Vulnerability Noise to Resilience: Rethinking Security in the AI Era

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-24 15:01:11Z | *Severity:* **Medium**

**Introduction:** AI-driven development is adding complexity to software supply chains, leaving security teams overwhelmed by vulnerabilities that may pose little actual risk. RapidFort explains how runtime visibility, container hardening, and automated remediation can reduce vulnerability noise and improve software resilience. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/from-vulnerability-noise-to-resilience-rethinking-security-in-the-ai-era/](https://www.bleepingcomputer.com/news/security/from-vulnerability-noise-to-resilience-rethinking-security-in-the-ai-era/)

---
### New Shirudo tool uses AI to shield unpatched Linux systems from exploits

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-24 13:34:23Z | *Severity:* **Medium**

**Introduction:** OpenAI and Cisco launched an open-source Linux security tool named Shirudo that deploys temporary runtime protections to block vulnerability exploitation while administrators prepare and roll out patches, without restarting services. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/new-shirudo-tool-uses-ai-to-shield-unpatched-linux-systems-from-exploits/](https://www.bleepingcomputer.com/news/security/new-shirudo-tool-uses-ai-to-shield-unpatched-linux-systems-from-exploits/)

---
### VMware vCenter Hit by Another Critical 9.8-Rated Auth Bypass Flaw After Zero-Day Exploitation

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-24 13:28:26Z | *Severity:* **High**

**Introduction:** Broadcom has shipped patches to address 23 vulnerabilities impacting VMware ESX, vCenter, Workstation, Fusion, and Avi Load Balancer, including one critical bug that could be abused to bypass authentication. The critical vulnerability, tracked as CVE-2026-123903, is rated 9.8 out of 10.0 on the CVSS scoring system. It resides in the VMware Directory Service ("vmdir"). "A malicious actor with...

**CVEs:** CVE-2026-123903

**Url:** [http://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html](http://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html)

---
### Okta Links ShinyHunters-Associated Vishing Group to New INCEPTION Data Leak Site

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-24 13:28:21Z | *Severity:* **Medium**

**Introduction:** A threat cluster previously assessed to be affiliated with the ShinyHunters extortion crew may have rebranded and continued operations under a new name called INCEPTION, according to Okta's Threat Intelligence team. The cluster, dubbed O-UNC-053, is characterized by the use of voice phishing (aka vishing) attacks to trick targets into entering credentials in phishing pages and approving...

**Url:** [http://thehackernews.com/2026/11/okta-links-shinyhunters-associated.html](http://thehackernews.com/2026/11/okta-links-shinyhunters-associated.html)

---
### CISA Adds Three Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-24 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added three new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-131914 Idunno AntiCsrf Deserialization of Untrusted Data Vulnerability&nbsp; CVE-2026-132165 Drupal Core Remote Code Execution Vulnerability&nbsp; CVE-2026-132224 Optimizely Web Experimentation External Control of Critical State Data Vulnerability&nbsp; These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-131914, CVE-2026-132165, CVE-2026-132224

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/24/cisa-adds-three-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/24/cisa-adds-three-known-exploited-vulnerabilities-catalog)

---
### OpenAI and Cisco Unveil AI-Assisted Linux Security Tool to Block Exploits Before Patching

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-24 06:02:57Z | *Severity:* **Medium**

**Introduction:** OpenAI and Cisco have teamed up to launch Shirudo (meaning "shield" in Japanese), an open-source Linux runtime that allows artificial intelligence (AI) agents to defend systems without downtime. "It lets agents write dynamic eBPF controls to shield systems from exploits, giving defenders more time to test and roll out patches," OpenAI said in a post on X. The AI upstart called the initiative a...

**Url:** [http://thehackernews.com/2026/11/openai-and-cisco-unveil-ai-assisted.html](http://thehackernews.com/2026/11/openai-and-cisco-unveil-ai-assisted.html)

---
### Hackers Exploit N-able MailAssure Flaw While AI Agents Exploit MONAI Label Zero-Day

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-24 06:02:45Z | *Severity:* **Critical**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Monday added two flaws impacting N-able MailAssure and MONAI Label to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The critical vulnerabilities are listed below - CVE-2026-134624 (CVSS score: 9.3) - A server-side request forgery (SSRF) vulnerability in N-able MailAssure's LDAP...

**CVEs:** CVE-2026-134624

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-n-able-mailassure-flaw.html](http://thehackernews.com/2026/11/hackers-exploit-n-able-mailassure-flaw.html)

---
### OpenRouter drops AI providers over leaked prompts and secrets

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-23 20:00:20Z | *Severity:* **Medium**

**Introduction:** OpenRouter removed three AI providers from its platform after discovering that they had violated their stated data-handling policies and exposed sensitive data. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/openrouter-drops-ai-providers-over-leaked-prompts-and-secrets/](https://www.bleepingcomputer.com/news/security/openrouter-drops-ai-providers-over-leaked-prompts-and-secrets/)

---
### Microsoft Azure flaw exploited to steal customers' API credentials  

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-23 19:42:20Z | *Severity:* **Medium**

**Introduction:** Microsoft is warning customers that a security vulnerability in Azure API Management (APIM) Classic tiers was exploited to steal stored API credentials, with Norwegian authorities linking the flaw to cyberattacks against energy companies. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/microsoft-azure-flaw-exploited-to-steal-customers-api-credentials/](https://www.bleepingcomputer.com/news/security/microsoft-azure-flaw-exploited-to-steal-customers-api-credentials/)

---
### Behind the Alias: How One Researcher Unmasked a Decade of Ransomware Actors

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-23 17:45:52Z | *Severity:* **Medium**

**Introduction:** Ransomware isn't slowing down. A new framework gives security teams the edge to trace attackers back to their source...

**Url:** [https://www.darkreading.com/cybersecurity-operations/alias-researcher-unmasked-ransomware-actors](https://www.darkreading.com/cybersecurity-operations/alias-researcher-unmasked-ransomware-actors)

---
### Critical binary-parser Flaw Enables JavaScript Injection via Malicious Parser Definitions

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-23 13:22:20Z | *Severity:* **Critical**

**Introduction:** A critical security flaw has been disclosed in the popular binary-parser library that could allow an attacker who controls parser definitions to execute arbitrary code. The vulnerability, tracked as CVE-2026-134814 (CVSS score: 9.2 / 8.1), is a case of code injection impacting binary-parser versions prior to 2.3.1. "Binary-parser before 2.3.1 contains a code injection vulnerability that allows...

**CVEs:** CVE-2026-134814

**Url:** [http://thehackernews.com/2026/11/critical-binary-parser-flaw-enables.html](http://thehackernews.com/2026/11/critical-binary-parser-flaw-enables.html)

---
### Hackers Exploit Critical ScreenConnect Flaw to Hijack MSP Technician PCs Without Warning

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-23 12:41:04Z | *Severity:* **Critical**

**Introduction:** Threat actors are exploiting a now-patched security flaw in ConnectWise ScreenConnect to target managed service provider (MSP) servers. The activity revolves around CVE-2026-84869 (CVSS score: 9.9), a critical ScreenConnect client flaw that allows a guest to transfer and execute a malicious payload on a connecting technician's host. "On November 12, 2026, we observed one managed service...

**CVEs:** CVE-2026-84869

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-critical-screenconnect.html](http://thehackernews.com/2026/11/hackers-exploit-critical-screenconnect.html)

---
### N-able Discloses Critical Mail Assure Vulnerability Found During Breach Investigation

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-23 12:28:09Z | *Severity:* **Medium**

**Introduction:** N-able yesterday disclosed a critical flaw it found while investigating the breach of its Mail Assure and SpamExperts Hosted Cloud, an email filtering service it runs for managed service providers. The bug, tracked as CVE-2026-134624, is a server-side request forgery (SSRF) flaw. It allowed a user with high-level API access to open connections to internal systems of the user's choosing on the...

**CVEs:** CVE-2026-134624

**Url:** [http://thehackernews.com/2026/11/n-able-discloses-critical-mail-assure.html](http://thehackernews.com/2026/11/n-able-discloses-critical-mail-assure.html)

---
### CISA Adds Two Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-23 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added two new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-133968 Project MONAI MONAI Label Path Traversal Vulnerability &nbsp;CVE-2026-134624 N-able Mail Assure (SpamExperts) Server-Side Request Forgery (SSRF) Vulnerability These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-133968, CVE-2026-134624

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/23/cisa-adds-two-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/23/cisa-adds-two-known-exploited-vulnerabilities-catalog)

---
### Hackers Exploit Critical ASP.NET Anti-CSRF Library Flaw Allowing Unauthenticated RCE

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-23 09:11:56Z | *Severity:* **High**

**Introduction:** Cybersecurity researchers have urged users to discontinue using a legacy ASP.NET anti-CSRF library named Idunno.AntiCsrf ("Idunno.AntiCsrf.dll") following the discovery of a critical vulnerability that has been exploited in the wild. The vulnerability, tracked as CVE-2026-131914, carries a CVSS score of 9.3 out of 10.0. The issue affects versions 0.9.1.0 and 0.9.1 Beta, and relates to an...

**CVEs:** CVE-2026-131914

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-critical-aspnet-anti.html](http://thehackernews.com/2026/11/hackers-exploit-critical-aspnet-anti.html)

---
### Hackers Exploited GL.iNet Cloud Flaw to Install Malware on Routers and KVM Devices

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-23 09:04:08Z | *Severity:* **Medium**

**Introduction:** Hackers exploited a vulnerability in GL.iNet's GoodCloud remote management service to install malware on some customer routers and KVM devices, the maker of travel routers and remote-access KVM hardware said in a security notice updated today. The company identified and fixed the flaw on Friday and blocked the access the attacker used, so devices can no longer be infected through this route...

**Url:** [http://thehackernews.com/2026/11/hackers-exploited-glinet-cloud-flaw-to.html](http://thehackernews.com/2026/11/hackers-exploited-glinet-cloud-flaw-to.html)

---
### CISA flags critical Cisco RCE flaw as actively exploited in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-23 07:44:19Z | *Severity:* **High**

**Introduction:** The US Cybersecurity and Infrastructure Security Agency (CISA) warned federal agencies that attackers are now exploiting a recently patched critical Cisco Expressway vulnerability in the wild. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/cisa-flags-critical-cisco-expressway-rce-flaw-as-actively-exploited/](https://www.bleepingcomputer.com/news/security/cisa-flags-critical-cisco-expressway-rce-flaw-as-actively-exploited/)

---
### Hackers exploit GL.iNet cloud flaw to infect routers, KVM devices

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-22 18:45:37Z | *Severity:* **Medium**

**Introduction:** GL.iNet has confirmed that hackers exploited a vulnerability in its cloud remote management services to install custom malware on customers' routers and KVM devices, with some affected users reporting backdoors and reverse shells giving remote access to infected devices. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/](https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/)

---
### Microsoft Entra Connect Health flaw exploited to steal tenant data

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-21 18:01:58Z | *Severity:* **Medium**

**Introduction:** Microsoft is warning organizations that it suffered a data breach after attackers exploited a vulnerability in its Entra Connect Health service to gain unauthorized access to administrator email addresses and tenant configuration information. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/](https://www.bleepingcomputer.com/news/security/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data/)

---
### GnuPG Warns Critical GPGME Flaw Could Expose App Data via Malicious OpenPGP Keys

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-21 11:05:53Z | *Severity:* **Medium**

**Introduction:** A malicious OpenPGP key with an unusually long user ID can trigger a critical memory bug in GPGME, the standard library that programs use to work with GnuPG. The GnuPG project warned yesterday that the flaw could be used to steal data from affected applications and has released fixed versions. The bug, tracked as CVE-2026-129975, affects all software that uses GPGME before version 2.3.0,...

**CVEs:** CVE-2026-129975

**Url:** [http://thehackernews.com/2026/11/gnupg-warns-critical-gpgme-flaw-could.html](http://thehackernews.com/2026/11/gnupg-warns-critical-gpgme-flaw-could.html)

---
### Attackers' AI Agents Found a Zero-Day in Medical-Imaging Software and Gained Root Access

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-21 11:03:17Z | *Severity:* **High**

**Introduction:** Suspected China-linked hackers used autonomous AI agents to find a previously unknown flaw in MONAI Label, an open-source medical imaging server, and gain root access to a university server, Amazon Threat Intelligence said this week. The flaw allows an attacker with no account to write files outside the server's storage folder, and it affects MONAI Label 0.8.5 and earlier in the default setup,...

**Url:** [http://thehackernews.com/2026/11/attackers-ai-agents-found-zero-day-in.html](http://thehackernews.com/2026/11/attackers-ai-agents-found-zero-day-in.html)

---
### Hackers Exploit Critical VMware, Cisco, and Apache Flaws as Espionage Attacks Emerge

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-21 08:49:13Z | *Severity:* **Critical**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Friday added four flaws impacting Apache Roller, Cisco Expressway, SAP NetWeaver, and Broadcom VMware vCenter to its Known Exploited Vulnerabilities (KEV), citing evidence of active exploitation. The vulnerabilities are listed below - CVE-2026-129448 (CVSS score: 9.8) - A deserialization of untrusted data vulnerability in...

**CVEs:** CVE-2026-129448

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-critical-vmware-cisco.html](http://thehackernews.com/2026/11/hackers-exploit-critical-vmware-cisco.html)

---
### CTO of ‘RansomwareHelp’ Indicted for Wire Fraud

*Source:* **Krebs on Security** | *Published (UTC):* 2026-11-21 00:36:39Z | *Severity:* **Medium**

**Introduction:** The chief technology officer and co-founder of ransomwarehelp.com, a six year old Florida business that claimed to use "advanced cryptographic tools" to restore data locked by ransomware, has been charged with wire fraud after an FBI sting operation found the company was simply paying the attackers for a decryption key and charging victims a markup for work that was never performed...

**Url:** [https://krebsonsecurity.com/2026/11/cto-of-ransomwarehelp-indicted-for-wire-fraud/](https://krebsonsecurity.com/2026/11/cto-of-ransomwarehelp-indicted-for-wire-fraud/)

---
### China's 'Armory Castle' Lays Siege to VMware vCenter Zero-Day

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-20 21:03:27Z | *Severity:* **High**

**Introduction:** During the last wave of major VMware vCenter security updates, a China-nexus threat group likely already had its next zero-day up its sleeve...

**Url:** [https://www.darkreading.com/cyberattacks-data-breaches/china-armory-castle-vmware-vcenter-zero-day](https://www.darkreading.com/cyberattacks-data-breaches/china-armory-castle-vmware-vcenter-zero-day)

---
### WhatsApp Patches 3 Security Flaws, Including Android Bug Suspected of Use in Scams

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-20 17:57:20Z | *Severity:* **Low**

**Introduction:** Meta-owned WhatsApp has addressed security vulnerabilities, including one impacting its Android app that it suspects may have been exploited in connection with scam messages. The vulnerability, tracked as CVE-2026-23871 (CVSS score: 3.5), has been described as a case of incomplete validation of external ad-reply URLs in WhatsApp for Android and WhatsApp Business for Android before 2.26.17.4...

**CVEs:** CVE-2026-23871

**Url:** [http://thehackernews.com/2026/11/whatsapp-patches-3-security-flaws.html](http://thehackernews.com/2026/11/whatsapp-patches-3-security-flaws.html)

---
### Hackers use autonomous AI tool Cairn to find zero-day, take over server

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-20 17:30:00Z | *Severity:* **High**

**Introduction:** Threat actors used the open-source AI penetration-testing framework Cairn to find a previously unknown vulnerability in a medical imaging application. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-use-autonomous-ai-tool-cairn-to-find-zero-day-take-over-server/](https://www.bleepingcomputer.com/news/security/hackers-use-autonomous-ai-tool-cairn-to-find-zero-day-take-over-server/)

---
### Bazuka Android Malware Uses Fake Screen Overlays to Hide Credential Theft and Device Control

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-20 16:58:16Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have disclosed details of a previously unknown Android malware framework called Bazuka that offers large language model (LLM) integration for victim management and control at scale. Dutch mobile security company ThreatFabric said it discovered the threat in late October 2026 during an investigation into an NFC-relay banking Trojan. "Bazuka is a full malware framework,...

**Url:** [http://thehackernews.com/2026/11/bazuka-android-malware-uses-fake-screen.html](http://thehackernews.com/2026/11/bazuka-android-malware-uses-fake-screen.html)

---
### CISA Adds Four Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-20 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2025-42884 SAP NetWeaver Improper Neutralization of Special Elements in Data Query Logic Vulnerability CVE-2026-76466 Cisco Expressway Series Use of Hard-coded Credentials Vulnerability CVE-2026-123890 VMWare vCenter Authentication Bypass Using an Alternate Path or Channel Vulnerability CVE-2026-129448 Apache Roller Deserialization of Untrusted Data Vulnerability These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise.&nbsp; Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied.&nbsp; While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria.&nbsp; Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance.&nbsp;...

**CVEs:** CVE-2025-42884, CVE-2026-76466, CVE-2026-123890, CVE-2026-129448

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/20/cisa-adds-four-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/20/cisa-adds-four-known-exploited-vulnerabilities-catalog)

---
### F5 releases emergency patches for critical BIG-IP RCE flaws

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-20 10:57:43Z | *Severity:* **Medium**

**Introduction:** US cybersecurity company F5 warned customers to patch five critical BIG-IP vulnerabilities that attackers can exploit to trigger denial-of-service (DoS) or gain remote code execution. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/f5-releases-emergency-patches-for-critical-big-ip-rce-flaws/](https://www.bleepingcomputer.com/news/security/f5-releases-emergency-patches-for-critical-big-ip-rce-flaws/)

---
### SonicWall Warns Gen 6 Firewalls Won't Get Security Patches, Even for Critical Flaws

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-20 10:38:22Z | *Severity:* **Medium**

**Introduction:** SonicWall has urged all customers still running Generation 6 firewalls to retire and replace them immediately and stop exposing the devices on the internet edge, citing security risks fueled by AI-assisted attacks. "Attackers now use automation and AI to find and exploit unsupported edge devices faster than ever," SonicWall said. "We expect internet-facing Gen 6 firewalls to be actively...

**Url:** [http://thehackernews.com/2026/11/sonicwall-warns-gen-6-firewalls-wont.html](http://thehackernews.com/2026/11/sonicwall-warns-gen-6-firewalls-wont.html)

---
### Hackers Exploit Critical Cisco Expressway Flaw, Breach Four Devices and Reach Internal Network

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-20 10:32:50Z | *Severity:* **Critical**

**Introduction:** Threat actors have been observed exploiting a recently disclosed critical security flaw in Cisco Expressway to breach a Russian organization shortly after the public release of a proof-of-concept (PoC) exploit. The activity involves the exploitation of CVE-2026-76466 (CVSS score: 9.8), a vulnerability that could allow an unauthenticated, remote attacker with network access to a Cisco Expressway...

**CVEs:** CVE-2026-76466

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-critical-cisco.html](http://thehackernews.com/2026/11/hackers-exploit-critical-cisco.html)

---
### China-Linked Hackers Exploit Critical VMware vCenter Zero-Day to Gain Admin Access and Steal Data

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-20 09:38:15Z | *Severity:* **Critical**

**Introduction:** The suspected China-nexus cyber espionage group known as Armory Castle (formerly UNC5221) has been attributed to the zero-day exploitation of a critical security flaw in VMware vCenter Server in early September 2026. The vulnerability, tracked as CVE-2026-123890 (CVSS score: 9.8), is a case of authentication bypass in the VMware Directory Service that could be exploited to gain unauthorized...

**CVEs:** CVE-2026-123890

**Url:** [http://thehackernews.com/2026/11/china-linked-hackers-exploit-critical.html](http://thehackernews.com/2026/11/china-linked-hackers-exploit-critical.html)

---
### New Unpatched Windows 0-Day FastUnlock Lets Someone Holding a Locked PC Run Programs on It

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-20 05:30:01Z | *Severity:* **High**

**Introduction:** A newly disclosed unpatched zero-day technique called FastUnlock lets someone with physical access to a locked Windows computer start programs without signing in. Whoever uses it gets only a limited account, not administrator control of the machine. The method was posted yesterday by a researcher who uses the handles MSNightmare and Nightmare Eclipse, and the endpoint-security firm ThreatLocker...

**Url:** [http://thehackernews.com/2026/11/new-unpatched-windows-0-day-fastunlock.html](http://thehackernews.com/2026/11/new-unpatched-windows-0-day-fastunlock.html)

---
### VMware patches vCenter zero-day exploited in attacks since September

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-20 00:26:25Z | *Severity:* **High**

**Introduction:** Broadcom has released security updates to fix a critical VMware vCenter Server authentication bypass vulnerability that Chinese-linked hackers have exploited in zero-day attacks since September 2026. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/](https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/)

---
### ASUS warns of critical hard-coded key flaw in Control Center Express

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-19 21:15:59Z | *Severity:* **Medium**

**Introduction:** ASUS released Control Center Express v1.7.29 to fix three critical vulnerabilities that could let remote attackers gain administrative control of the management console and the devices it manages. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/asus-warns-of-critical-hard-coded-key-flaw-in-control-center-express/](https://www.bleepingcomputer.com/news/security/asus-warns-of-critical-hard-coded-key-flaw-in-control-center-express/)

---
### Critical PHP Flaws Allow Code Execution, But Don't Panic 'PHP2Shell'-Style

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-19 19:57:31Z | *Severity:* **Medium**

**Introduction:** November's monthly security release patches seven critical PHP flaws that should be addressed ASAP, though experts say exploitability varies and depends heavily on configuration...

**Url:** [https://www.darkreading.com/application-security/critical-php-flaws-code-execution-panic-php2shell](https://www.darkreading.com/application-security/critical-php-flaws-code-execution-panic-php2shell)

---
### Navigating Vulnerability Hysteria in the AI Era

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-19 19:46:44Z | *Severity:* **Medium**

**Introduction:** This installment of the Reporters' Notebook video series examines the fallout from recent high-severity flaw disclosures, exploring how fears of AI-assisted exploits trigger widespread panic, operational disruptions, and growing warning fatigue...

**Url:** [https://www.darkreading.com/vulnerabilities-threats/navigating-vulnerability-hysteria-ai-era](https://www.darkreading.com/vulnerabilities-threats/navigating-vulnerability-hysteria-ai-era)

---
### ThreatsDay: GPT-6.2 Jailbreak Flaws, BubbleLoader PNG Malware, $500M Ransom Demands + 17 More Stories

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 18:47:58Z | *Severity:* **Medium**

**Introduction:** The easiest way to fool someone is to give them something they already expect. A job offer. A message about a service outage. A familiar app. Nothing looks strange at first. And that's the problem. This week's stories show how ordinary things are being used to steal data, spread malware, and get people to hand over access. There's another shift worth watching. AI is making some attacks easier...

**Url:** [http://thehackernews.com/2026/11/threatsday-gpt-62-jailbreak-flaws.html](http://thehackernews.com/2026/11/threatsday-gpt-62-jailbreak-flaws.html)

---
### phpAfterShell Explained: How Hackers Could Turn a PHP Session Flaw Into Code Execution

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 16:59:56Z | *Severity:* **Medium**

**Introduction:** PHP's default file-based session storage can be made to return objects an attacker chose, by cutting off a session write at the right moment. When combined with a second weakness, such as a suitable gadget chain in the app, those objects can allow the attacker to run code on the server. Today's PHP releases fix the flaw, called phpAfterShell. The flaw is tracked as CVE-2026-126714 and rated...

**CVEs:** CVE-2026-126714

**Url:** [http://thehackernews.com/2026/11/phpaftershell-explained-how-hackers.html](http://thehackernews.com/2026/11/phpaftershell-explained-how-hackers.html)

---
### PHP security updates fix 18 flaws, including critical RCE bugs

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-19 16:28:23Z | *Severity:* **Medium**

**Introduction:** The PHP development team released security updates addressing 18 vulnerabilities, including critical flaws that could allow unauthenticated attackers to remotely execute code on vulnerable servers. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/php-security-updates-fix-18-flaws-including-critical-rce-bugs/](https://www.bleepingcomputer.com/news/security/php-security-updates-fix-18-flaws-including-critical-rce-bugs/)

---
### PHP Fixes 7 Critical Flaws, Including Bugs That Could Allow Remote Code Execution

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 15:18:07Z | *Severity:* **Medium**

**Introduction:** The PHP Foundation has released security updates to address multiple critical security flaws that could be exploited to achieve remote code execution on affected deployments, including CVE-2026-115560. The release of the patch follows an advance notice in which the project maintainers alerted users to multiple critical vulnerabilities affecting all supported PHP versions under specific...

**CVEs:** CVE-2026-115560

**Url:** [http://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html](http://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html)

---
### Critical VMware vCenter Zero-Day Flaw Lets Network Attackers Bypass Authentication

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 15:11:06Z | *Severity:* **High**

**Introduction:** A critical flaw in VMware vCenter lets an attacker with network access bypass authentication and gain unauthorized access to the system, Broadcom, which owns VMware, said in an advisory published today. Fixed versions are out for all supported branches, and the company lists no workaround. vCenter is the central console for managing an organization's ESX hosts and virtual machines. The...

**Url:** [http://thehackernews.com/2026/11/critical-vmware-vcenter-flaw-cvss-98.html](http://thehackernews.com/2026/11/critical-vmware-vcenter-flaw-cvss-98.html)

---
### Five warning signs of ransomware breach before encryption or data theft

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-19 15:00:10Z | *Severity:* **Medium**

**Introduction:** Ransomware attacks often involve credential theft, lateral movement, and attempts to disable security controls long before encryption begins. Acronis examines five warning signs that can help defenders detect intrusions earlier, contain malicious activity, and protect critical systems and backups. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/five-warning-signs-of-ransomware-breach-before-encryption-or-data-theft/](https://www.bleepingcomputer.com/news/security/five-warning-signs-of-ransomware-breach-before-encryption-or-data-theft/)

---
### Critical NGINX ‘NGINX2Root’ bugs let attackers hijack servers

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-19 14:57:24Z | *Severity:* **Medium**

**Introduction:** Two critical NGINX vulnerabilities dubbed "nginx2root" allow unauthenticated attackers to execute code remotely on vulnerable web servers, with researchers demonstrating how the flaws can be chained with a Linux kernel bug to gain root access. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/critical-nginx-nginx2root-bugs-let-attackers-hijack-servers/](https://www.bleepingcomputer.com/news/security/critical-nginx-nginx2root-bugs-let-attackers-hijack-servers/)

---
### Drupal Patches Critical Installer Flaw That Could Give Unauthenticated Attackers Control of Sites

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 14:33:06Z | *Severity:* **Medium**

**Introduction:** Under specific conditions, a critical vulnerability in Drupal core can allow an attacker without login credentials to use the built-in installer to attempt to reinstall a site. That can lead to a site takeover or remote code execution, and the project rates the vulnerable configurations as uncommon. Fixed releases for all supported branches shipped yesterday. The Drupal Security Team disclosed...

**Url:** [http://thehackernews.com/2026/11/drupal-patches-critical-installer-flaw.html](http://thehackernews.com/2026/11/drupal-patches-critical-installer-flaw.html)

---
### Drupal patches critical RCE flaw, warns exploits may surface quickly

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-19 13:08:08Z | *Severity:* **Medium**

**Introduction:** The Drupal Security Team has patched a critical remote code execution vulnerability that can let attackers take over vulnerable sites. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/drupal-patches-critical-rce-flaw-warns-exploits-may-surface-quickly/](https://www.bleepingcomputer.com/news/security/drupal-patches-critical-rce-flaw-warns-exploits-may-surface-quickly/)

---
### NVIDIA investigating Gentlemen ransomware breach claims

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-19 09:23:21Z | *Severity:* **Medium**

**Introduction:** NVIDIA is investigating claims of a security breach after the Gentlemen ransomware group has added the company to its dark web data leak site. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/nvidia-investigating-gentlemen-ransomware-breach-claims/](https://www.bleepingcomputer.com/news/security/nvidia-investigating-gentlemen-ransomware-breach-claims/)

---
### Ruby Ships Fixes for 7 Flaws, Including Critical Ruby2Shell, Said to Hit Default Rails Apps Pre-Auth

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 08:42:11Z | *Severity:* **Medium**

**Introduction:** Ruby contains seven memory-safety flaws in its regular expression engine and its string case-conversion code. For five of them, its maintainers say, proof-of-concept exploits, or PoCs, have shown that crafted input can run code on the machine. "We are aware of PoCs that prove some of them can be used to trigger remote code execution," the maintainers said. The project released fixed versions...

**Url:** [http://thehackernews.com/2026/11/ruby-releases-fixes-for-7-regex-and.html](http://thehackernews.com/2026/11/ruby-releases-fixes-for-7-regex-and.html)

---
### Researcher Demonstrates Database RCE Exploits Affecting PostgreSQL, MySQL and Oracle

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 08:14:00Z | *Severity:* **Medium**

**Introduction:** Low-privilege database accounts that cannot read a single application table can still be used to run code on the database server itself, a researcher has shown, by reaching memory-corruption bugs in the engine code behind ordinary SQL. The exploits, published yesterday, are the researcher's proofs of concept against PostgreSQL, MySQL and ClickHouse, plus a separate Oracle chain that needs no...

**Url:** [http://thehackernews.com/2026/11/researcher-demonstrates-database-rce.html](http://thehackernews.com/2026/11/researcher-demonstrates-database-rce.html)

---
### CISA Warns of 4 Exploited Flaws Linked to Ransomware, Cryptomining, and LLMjacking Attacks

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 08:00:00Z | *Severity:* **Medium**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Wednesday added four vulnerabilities impacting Synology DiskStation Manager (DSM), BerriAI LiteLLM, Apache Axis, and Vanderbilt University Research Electronic Data Capture (REDCap) to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The vulnerabilities are listed below -...

**Url:** [http://thehackernews.com/2026/11/cisa-warns-of-4-exploited-flaws-linked.html](http://thehackernews.com/2026/11/cisa-warns-of-4-exploited-flaws-linked.html)

---
### PHP Warns of Critical Security Flaws Affecting All Supported Versions, Fixes Coming November 19

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-19 04:33:46Z | *Severity:* **Medium**

**Introduction:** The maintainers of the PHP programming language on Wednesday issued an advisory announcing an upcoming security release that addresses critical flaws. The release is scheduled for November 19, 2026, between 2 and 2:30 p.m. UTC. "These releases are part of PHP's regular four-week release cycle and will address security vulnerabilities affecting all supported PHP versions," the maintainers said...

**Url:** [http://thehackernews.com/2026/11/php-warns-of-critical-security-flaws.html](http://thehackernews.com/2026/11/php-warns-of-critical-security-flaws.html)

---
### Ukraine, FBI arrest ransomware gang members tied to $40M in ransoms

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-18 23:08:33Z | *Severity:* **Medium**

**Introduction:** Ukrainian authorities, working with the FBI, have arrested four suspected members of an international ransomware organization linked to more than $40.5 million in ransom payments from at least 28 companies worldwide. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/ukraine-fbi-arrest-ransomware-gang-members-tied-to-40m-in-ransoms/](https://www.bleepingcomputer.com/news/security/ukraine-fbi-arrest-ransomware-gang-members-tied-to-40m-in-ransoms/)

---
### F5 Warns 6 Critical BIG-IP Flaws Can Crash Traffic in Specific Setups, May Allow RCE

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-18 18:15:39Z | *Severity:* **Medium**

**Introduction:** Six critical vulnerabilities in F5 BIG-IP allow an attacker to crash the Traffic Management Microkernel (TMM) without logging in, disrupting traffic until the TMM restarts. Each flaw needs a specific setup on a virtual server: an iRule that uses a particular command, or an APM policy that includes two particular kinds of agent. F5, which makes BIG-IP, disclosed the flaws today and says they...

**Url:** [http://thehackernews.com/2026/11/f5-warns-6-critical-big-ip-flaws-can.html](http://thehackernews.com/2026/11/f5-warns-6-critical-big-ip-flaws-can.html)

---
### Critical Apache Roller RCE Flaw Under Active Exploitation, No Authentication Required

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-18 17:10:45Z | *Severity:* **Critical**

**Introduction:** A critical security flaw in Apache Roller, an open-source, Java-based blogging platform, has come under active exploitation in the wild, according to the Apache Software Foundation (ASF) The vulnerability, tracked as CVE-2026-129448 (CVSS score: 9.8), is a case of unauthenticated deserialization in the XML-RPC endpoint that could lead to remote code execution. "Deserialization of Untrusted...

**CVEs:** CVE-2026-129448

**Url:** [http://thehackernews.com/2026/11/critical-apache-roller-rce-flaw-under.html](http://thehackernews.com/2026/11/critical-apache-roller-rce-flaw-under.html)

---
### New EggStreme Malware Variant Goes Silent to Evade Security Tools in Government Attacks

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-18 14:11:28Z | *Severity:* **Medium**

**Introduction:** The suspected Chinese advanced persistent threat (APT) group behind the sophisticated EggStreme malware has rebuilt its toolkit as it continues to target government organizations in the Philippines. "When attackers are exposed, the cheap response is to rotate," Bitdefender said in a technical report shared with The Hacker News. "A file hash changes with every recompile, a domain costs a few...

**Url:** [http://thehackernews.com/2026/11/eggstreme-hackers-rebuild-malware-with.html](http://thehackernews.com/2026/11/eggstreme-hackers-rebuild-malware-with.html)

---
### CISA Adds Four Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-18 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation.&nbsp; CVE-2024-10441 Synology DiskStation Manager (DSM) Improper Encoding or Escaping of Output Vulnerability CVE-2026-40217 BerriAI LiteLLM Unprotected Alternate Channel Vulnerability CVE-2026-90436 Apache Axis Unsafe Reflection Vulnerability CVE-2026-90817 Vanderbilt University Research Electronic Data Capture (REDCap) Code Injection Vulnerability These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise.&nbsp; Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied.&nbsp; While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria.&nbsp; Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance.&nbsp;...

**CVEs:** CVE-2024-10441, CVE-2026-40217, CVE-2026-90436, CVE-2026-90817

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/18/cisa-adds-four-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/18/cisa-adds-four-known-exploited-vulnerabilities-catalog)

---
### Apache warns of Roller RCE vulnerability exploited in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-18 10:35:05Z | *Severity:* **Medium**

**Introduction:** Apache has released security updates to address a critical Roller flaw that threat actors are exploiting to gain code execution on vulnerable servers. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/apache-warns-of-roller-rce-vulnerability-exploited-in-attacks/](https://www.bleepingcomputer.com/news/security/apache-warns-of-roller-rce-vulnerability-exploited-in-attacks/)

---
### Hackers Exploiting Critical Puppet RCE Flaw Affecting Enterprise Management Servers

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-18 08:24:31Z | *Severity:* **Critical**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Tuesday added a critical security flaw impacting Perforce Puppet, an enterprise infrastructure-as-code (IaC) and configuration management platform, to its Known Exploited Vulnerabilities (KEV) catalog, citing reports of active exploitation. The vulnerability, tracked as CVE-2026-115731 (CVSS score: 9.4), is a case of...

**CVEs:** CVE-2026-115731

**Url:** [http://thehackernews.com/2026/11/hackers-exploiting-critical-puppet-rce.html](http://thehackernews.com/2026/11/hackers-exploiting-critical-puppet-rce.html)

---
### CISA Urges Immediate Patching of Java4Shell Flaw That Could Allow Remote Code Execution

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-18 08:24:23Z | *Severity:* **High**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has urged organizations to immediately patch a newly disclosed critical security flaw impacting Oracle Java. The flaw, tracked as CVE-2026-114938 (CVSS score: 8.1), refers to a case of out-of-bounds write that can lead to denial-of-service (DoS) or remote code execution under certain conditions. "This critical memory-corruption...

**CVEs:** CVE-2026-114938

**Url:** [http://thehackernews.com/2026/11/cisa-urges-immediate-patching-of.html](http://thehackernews.com/2026/11/cisa-urges-immediate-patching-of.html)

---
### Attackers Used Optimizely to A/B Test Malware on Top Websites

*Source:* **Krebs on Security** | *Published (UTC):* 2026-11-18 02:52:04Z | *Severity:* **Medium**

**Introduction:** At least 178 top web destinations unwittingly served a variety of malware exploits against visitors over the past 24 hours thanks to a security vulnerability involving Optimizely, a company that helps websites customize user experiences and test out new features. Experts say the incident, which saw data-stealing malicious software silently injected into sites like the BBC, CNN, Equifax, Ledger and Zoom, was exacerbated by the reality that few popular websites enforce strict rules on the sources of third-party content...

**Url:** [https://krebsonsecurity.com/2026/11/attackers-used-optimizely-to-a-b-test-malware-on-top-websites/](https://krebsonsecurity.com/2026/11/attackers-used-optimizely-to-a-b-test-malware-on-top-websites/)

---
### Critical Java4Shell flaw allows RCE attacks on major Java applications

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-17 23:04:21Z | *Severity:* **Medium**

**Introduction:** A critical vulnerability dubbed Java4Shell in OpenJDK, the open-source implementation of Java, can allow unauthenticated attackers to remotely execute code on popular enterprise applications, including Jenkins, Atlassian Jira, Confluence, and Keycloak. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/critical-java4shell-flaw-allows-rce-attacks-on-major-java-applications/](https://www.bleepingcomputer.com/news/security/critical-java4shell-flaw-allows-rce-attacks-on-major-java-applications/)

---
### Optimizely Malware Attacks Highlight Third-Party Vendor Risks

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-17 22:34:22Z | *Severity:* **Medium**

**Introduction:** At least 178 organizations, including several major brands, unwittingly exposed website visitors to hydra-like malware via a third-party platform...

**Url:** [https://www.darkreading.com/cyber-risk/optimizely-malware-attacks-third-party-vendor-risks](https://www.darkreading.com/cyber-risk/optimizely-malware-attacks-third-party-vendor-risks)

---
### Cloud keys leaked in Docker Hub images are stolen within seconds

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-17 21:27:17Z | *Severity:* **Medium**

**Introduction:** Credentials and access secrets exposed in public Docker Hub images are being extracted and exploited by attackers within as little as eight seconds of publication. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/cloud-keys-leaked-in-docker-hub-images-are-stolen-within-seconds/](https://www.bleepingcomputer.com/news/security/cloud-keys-leaked-in-docker-hub-images-are-stolen-within-seconds/)

---
### 'TheMailer' Phishing Kit Puts AI in the Driver's Seat

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-17 20:58:13Z | *Severity:* **Medium**

**Introduction:** The commercial kit uses attacker-supplied AI models to personalize lures, evade spam filters, and scale campaigns to tens of thousands of targets...

**Url:** [https://www.darkreading.com/perimeter/themailer-phishing-kit-ai-drivers-seat](https://www.darkreading.com/perimeter/themailer-phishing-kit-ai-drivers-seat)

---
### Researchers Claim Two RCE Exploits That Bypass Telegram’s New Android Defenses

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-17 19:34:20Z | *Severity:* **Medium**

**Introduction:** A malicious widget can bypass the security filter that Telegram added to its Android app last week and run code outside it, according to NebuSec, a security company. Widgets are small interactive blocks that bots send inside chat messages, and their JavaScript runs on the user's phone. The researchers ran their demonstration on a Telegram test server, because only approved bots can send...

**Url:** [http://thehackernews.com/2026/11/researchers-claim-two-rce-exploits-that.html](http://thehackernews.com/2026/11/researchers-claim-two-rce-exploits-that.html)

---
### Oracle to Patch 11 Java Flaws Today as Critical OpenJDK RCE (CVE-2026-114938) Report Emerges

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-17 15:17:36Z | *Severity:* **Medium**

**Introduction:** Oracle is preparing to release security patches for 11 vulnerabilities in Java SE on Tuesday, November 17, 2026, all of which may be exploited remotely without authentication, as separate reports warn of a potentially critical remote code execution (RCE) flaw affecting OpenJDK. The 11 vulnerabilities carry a maximum CVSS 3.1 severity score of 8.1, according to Oracle's advance security notice...

**CVEs:** CVE-2026-114938

**Url:** [http://thehackernews.com/2026/11/oracle-to-patch-11-java-flaws-today-as.html](http://thehackernews.com/2026/11/oracle-to-patch-11-java-flaws-today-as.html)

---
### Inside Modern Phishing Kits Built to Steal Microsoft 365 Sessions

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-17 15:01:11Z | *Severity:* **Medium**

**Introduction:** Huntress researchers break down how EvilTokens, Knight Office, and Kali365 capture and replay M365 tokens, plus how defenders can detect and contain them. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/inside-modern-phishing-kits-built-to-steal-microsoft-365-sessions/](https://www.bleepingcomputer.com/news/security/inside-modern-phishing-kits-built-to-steal-microsoft-365-sessions/)

---
### Critical Java Vulnerability Requires Immediate Patching

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-17 12:00:00Z | *Severity:* **Medium**

**Introduction:** Purpose CISA strongly urges organizations to immediately patch the recently disclosed Oracle Java vulnerability CVE-2026-114938. This critical memory-corruption vulnerability, known as “Java4Shell,” affects the Base64 decoder of the x86-64 HotSpot Java Virtual Machine (JVM), which is part of the Java Development Kit (JDK). Specially crafted Base64 input could crash the JVM and allow for unauthenticated remote code execution. Actions to take CISA urges organizations to take the following actions: Identify affected Java installations. Review your software inventory for JDKs and Java runtimes, including those bundled with third-party applications or included in container images and appliances. Note: JDKs and Java runtimes may not appear as separate entries in software inventories. Apply relevant Java and vendor patches as soon as they are available, prioritizing internet-facing systems. If immediate patching is not feasible, implement temporary compensating controls, such as restricting and validating Base64 input at the application boundary, enforcing input-size limits, and limiting unauthenticated access. Review Oracle’s security advisory for guidance on patching and affected products and versions. &nbsp;Monitor for indicators of suspicious activity, including rogue runtimes, unexpected JVM crashes, and suspicious Java processes. Resources CISA urges network defenders to review the following resource and apply necessary updates: Vendor Guidance Oracle’s Security Advisory: Critical Security Patch Update – November 2026 Disclaimer The information in this report is being provided “as is” for informational purposes only. CISA does not endorse any commercial entity, product, company, or service, including any entities, products, or services linked within this document. Any reference to specific commercial entities, products, processes, or services by service mark, trademark, manufacturer, or otherwise, does not constitute or imply endorsement, recommendation, or favoring by CISA. Acknowledgements&nbsp; The Canadian Centre for Cyber Security (Cyber Centre) contributed to this Alert...

**CVEs:** CVE-2026-114938

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching](https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching)

---
### CISA Adds One Known Exploited Vulnerability to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-17 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added one new vulnerability to its&nbsp;Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-115731 Perforce Puppet Enterprise Deserialization of Untrusted Data Vulnerability This type of vulnerability is a frequent attack vector for malicious cyber actors and poses significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of&nbsp;KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the&nbsp;specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s&nbsp;KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-115731

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/17/cisa-adds-one-known-exploited-vulnerability-catalog](https://www.cisa.gov/news-events/alerts/2026/11/17/cisa-adds-one-known-exploited-vulnerability-catalog)

---
### Ransomware affiliate suspect extradited to US, faces 27 years in prison

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-17 07:25:44Z | *Severity:* **Medium**

**Introduction:** A Kazakh national has been extradited from Italy to face charges alleging he targeted US schools, hospitals, and healthcare entities in ransomware attacks. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/alleged-inc-lynx-ransomware-affiliate-extradited-to-us-faces-27-years-in-prison/](https://www.bleepingcomputer.com/news/security/alleged-inc-lynx-ransomware-affiliate-extradited-to-us-faces-27-years-in-prison/)

---
### Hijacked Optimizely Scripts Served Card Skimmer and iOS Exploit Kits to CNN, BBC and Zoom Visitors

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-17 07:12:13Z | *Severity:* **Medium**

**Introduction:** An attacker exploited a flaw in Optimizely Web Experimentation to plant malicious code in some of the scripts that customers' websites load from the service, Optimizely said early today. Visitors to sites run by at least 178 organizations, including CNN, the BBC and Zoom, received the code yesterday, according to Report URI, a firm that monitors the scripts websites run. The code was built to...

**Url:** [http://thehackernews.com/2026/11/hijacked-optimizely-scripts-served-card.html](http://thehackernews.com/2026/11/hijacked-optimizely-scripts-served-card.html)

---
### N-able Patches 17 N-central Flaws as Attackers Exploit Earlier Bugs to Deploy Crypto Miners

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-17 05:00:34Z | *Severity:* **Medium**

**Introduction:** N-able has released a new security update to address additional critical security flaws impacting N-central. Describing N-central 2026.4 Hotfix 3 as a critical security update, the company said it includes a number of security patches and fixes that enhance the security of the Remote Monitoring and Management (RMM) and Unified Endpoint Management (UEM) platform. "HF3 builds on the...

**Url:** [http://thehackernews.com/2026/11/n-able-patches-17-n-central-flaws-as.html](http://thehackernews.com/2026/11/n-able-patches-17-n-central-flaws-as.html)

---
### Optimizely hack infected CNN, Fox News, BBC, Salesforce sites with malware

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-17 02:12:17Z | *Severity:* **Medium**

**Introduction:** A suspected supply chain attack targeting Optimizely has led to malicious JavaScript being loaded on numerous popular websites, including Zoom, CNN, Fox News, BBC, Salesforce, and GitLab, exposing visitors to scripts designed to steal cryptocurrency and payment information and exploit vulnerabilities in iOS devices. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/optimizely-supply-chain-attack-delivers-malware-to-cnn-fox-news-bbc-salesforce-sites/](https://www.bleepingcomputer.com/news/security/optimizely-supply-chain-attack-delivers-malware-to-cnn-fox-news-bbc-salesforce-sites/)

---
### Ransomware Attacks Increase Behind AI, But Payments Decline

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-16 19:56:05Z | *Severity:* **Medium**

**Introduction:** Large language models and other AI systems allow a growing number of ransomware groups to create convincing phishing emails and identify sensitive data quickly...

**Url:** [https://www.darkreading.com/threat-intelligence/ransomware-attacks-increase-ai-payments-decline](https://www.darkreading.com/threat-intelligence/ransomware-attacks-increase-ai-payments-decline)

---
### Google Finds Hackers Using AI Agents to Build and Run Exploits From Software Patches

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-16 14:00:00Z | *Severity:* **Medium**

**Introduction:** Google on Monday revealed that adversarial use of artificial intelligence (AI) by threat actors has gone beyond manual prompting to deploying autonomous multi-agent offensive frameworks like ARTEX, CAIRN, CyberStrikeAI, and PentAGI to execute multi-stage intrusions at greater operational velocity. In tandem, threat actors are leveraging the power and capabilities of large language models (LLMs)...

**Url:** [http://thehackernews.com/2026/11/google-finds-hackers-using-ai-agents-to.html](http://thehackernews.com/2026/11/google-finds-hackers-using-ai-agents-to.html)

---
### Six Unpatched Danfoss Refrigeration Controller Flaws Could Allow Remote Takeover Without Login

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-16 12:34:21Z | *Severity:* **Medium**

**Introduction:** Six flaws in Danfoss AK-SM800A refrigeration controllers could let a remote attacker take over a controller without logging in, Dutch security consultancy Midnight Blue said earlier this week. No patch is available, and the researchers say the newest firmware, version 5.4.0, does not fix the flaws. Government cybersecurity agencies in Belgium, Ireland and Germany told operators this week to...

**Url:** [http://thehackernews.com/2026/11/six-unpatched-danfoss-refrigeration.html](http://thehackernews.com/2026/11/six-unpatched-danfoss-refrigeration.html)

---
### Retadup Worm Resurfaces 7 Years After Takedown to Spread CoffeeLoader Malware

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-16 12:33:18Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have disclosed details of a new variant of CoffeeLoader, a malware designed to deliver additional payloads to infected machines. "On launch, the NSIS-based installer executable dropped a file named '7z.dll' into a temporary directory and ran it through rundll32.exe," Kaspersky said in an analysis published today. "The '7z.dll' file was a patched version of the...

**Url:** [http://thehackernews.com/2026/11/retadup-worm-resurfaces-7-years-after.html](http://thehackernews.com/2026/11/retadup-worm-resurfaces-7-years-after.html)

---
### SANSAR Linux Cryptomining Malware Uses Modified NVIDIA Library to Hide GPU Activity

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-16 09:32:57Z | *Severity:* **Medium**

**Introduction:** A financially motivated threat activity cluster tracked as REF3364 has been attributed to a Linux-focused cryptocurrency mining operation that tampers with the readings used to detect high GPU workloads. Central to the intrusion is a toolkit called SANSAR, a Rust-based orchestrator that receives commands over the TOR anonymity network to manage CPU and GPU miners. The activity was observed in...

**Url:** [http://thehackernews.com/2026/11/sansar-linux-cryptomining-malware-uses.html](http://thehackernews.com/2026/11/sansar-linux-cryptomining-malware-uses.html)

---
### New NoisyTCP vulnerability lets attackers crash Linux servers

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-16 09:30:04Z | *Severity:* **Medium**

**Introduction:** An 11-year-old Linux kernel vulnerability, dubbed NoisyTCP, affects almost all Linux distributions and lets attackers crash systems running Nginx, Apache, and SSH servers with default configurations. [...]...

**Url:** [https://www.bleepingcomputer.com/news/linux/new-noisytcp-linux-kernel-flaw-lets-attackers-crash-servers/](https://www.bleepingcomputer.com/news/linux/new-noisytcp-linux-kernel-flaw-lets-attackers-crash-servers/)

---
### BO Team Exploits Log4Shell in VMware vCenter, Compromises Russian Firm's Code-Signing Server

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-16 06:53:34Z | *Severity:* **Medium**

**Introduction:** An investigation into suspicious activity within a Russian software developer's network has uncovered a months-long compromise of its development infrastructure and a software code-signing server. The activity, documented by Kaspersky's ICS CERT team after it was contacted by the affected developer in June 2025, has been attributed to a threat actor named BO Team (aka Black Owl, Hoody Hyena,...

**Url:** [http://thehackernews.com/2026/11/bo-team-exploits-log4shell-in-vmware.html](http://thehackernews.com/2026/11/bo-team-exploits-log4shell-in-vmware.html)

---
### Attackers Exploit UnrealIRCd Flaw That Enables Server-Level Command Injection

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-14 12:38:35Z | *Severity:* **High**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Friday added a high-severity security flaw impacting UnrealIRCd, an open-source Internet Relay Chat (IRC) server, to its Known Exploited Vulnerabilities (KEV) catalog, following reports of active exploitation. The vulnerability, tracked as CVE-2026-114713 (CVSS score: 8.6), is a case of improper neutralization of delimiters...

**CVEs:** CVE-2026-114713

**Url:** [http://thehackernews.com/2026/11/attackers-exploit-unrealircd-flaw-that.html](http://thehackernews.com/2026/11/attackers-exploit-unrealircd-flaw-that.html)

---
### How one AI agent exposed five critical enterprise security gaps

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-13 15:01:11Z | *Severity:* **Medium**

**Introduction:** An AI agent built to automate invoice processing could be manipulated into changing vendor bank details through a malicious email, without triggering traditional security alerts. Token Security examines five critical AI agent security gaps and shares practical guidance from industry security leaders on preventing them. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/how-one-ai-agent-exposed-five-critical-enterprise-security-gaps/](https://www.bleepingcomputer.com/news/security/how-one-ai-agent-exposed-five-critical-enterprise-security-gaps/)

---
### CISA Adds Two Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-13 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added two new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-114713 UnrealIRCd Improper Neutralization of Delimiters Vulnerability CVE-2026-123039 Check Point Multiple Products Incorrect Permission Assignment for Critical Resource Vulnerability These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-114713, CVE-2026-123039

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/13/cisa-adds-two-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/13/cisa-adds-two-known-exploited-vulnerabilities-catalog)

---
### Check Point warns of zero-day flaw exploited for root access

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-13 10:44:22Z | *Severity:* **High**

**Introduction:** Check Point Software has released emergency hotfixes to address a high-severity flaw that hackers have been exploiting to gain root privileges and establish persistence on vulnerable devices since late October. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/check-point-patches-zero-day-that-lets-hackers-get-root-access/](https://www.bleepingcomputer.com/news/security/check-point-patches-zero-day-that-lets-hackers-get-root-access/)

---
### Hackers Exploit PHP2Shell Flaws in Check Point Gateways to Deploy TSGA Backdoor and Wipe ESXi Files

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-13 08:05:49Z | *Severity:* **Medium**

**Introduction:** An unknown threat actor has been observed targeting unpatched Check Point Security Gateways to obtain initial access via the PHP2Shell vulnerabilities and then a previously unreported local privilege escalation flaw in Gaia OS&nbsp; to deploy a backdoor called TSGA. The activity, detailed by Check Point, began on October 30, 2026, and targeted Israeli organizations, with a broader follow-up...

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-php2shell-flaws-in.html](http://thehackernews.com/2026/11/hackers-exploit-php2shell-flaws-in.html)

---
### Hackers Exploit N-central Flaws to Infect 21 Servers, Including 19 Running Hotfix 2

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-13 05:43:28Z | *Severity:* **Medium**

**Introduction:** N-able on Thursday said it's taking additional precautions in the wake of public disclosure of a new set of flaws tracked as 4EverAble2Shell and Agent2Shell. "We are restricting certain N-central features and integrations," the company said in a Thursday update. "These measures may affect some functionality, but we believe taking additional precautions while remediation is completed is the...

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-n-central-flaws-to.html](http://thehackernews.com/2026/11/hackers-exploit-n-central-flaws-to.html)

---
### New worm-like 'SCKit' malware targets MSPs in ScreenConnect attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-12 22:53:10Z | *Severity:* **Medium**

**Introduction:** A new worm-like malware toolkit named SCKit was deployed in the recent ScreenConnect attacks targeting managed service providers (MSPs), designed to spread from infected customer devices to MSP technicians' computers and compromise additional managed networks. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/new-worm-like-sckit-malware-targets-msps-in-screenconnect-attacks/](https://www.bleepingcomputer.com/news/security/new-worm-like-sckit-malware-targets-msps-in-screenconnect-attacks/)

---
### New N-able "4EverAble2Shell" zero-day exploited hours after PoC released

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-12 19:51:16Z | *Severity:* **High**

**Introduction:** Hackers are actively exploiting a newly disclosed N-able N-central zero-day vulnerability dubbed "4EverAble2Shell" to compromise servers and deploy cryptocurrency miners, with researchers reporting at least 21 affected systems, including 19 running the company's latest security update. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/new-n-able-4everable2shell-zero-day-exploited-hours-after-poc-released/](https://www.bleepingcomputer.com/news/security/new-n-able-4everable2shell-zero-day-exploited-hours-after-poc-released/)

---
### Apache HTTP Server patches critical HTTP/2 remote code execution flaw

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-12 19:12:55Z | *Severity:* **Medium**

**Introduction:** A critical vulnerability in the HTTP/2 module of Apache HTTP Server could be exploited by an unauthenticated attacker to obtain remote code execution (RCE). [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/apache-http-server-patches-critical-http-2-remote-code-execution-flaw/](https://www.bleepingcomputer.com/news/security/apache-http-server-patches-critical-http-2-remote-code-execution-flaw/)

---
### New SignDrop Zero-Day Exploit Turns Windows CLFS Security Feature Into SYSTEM Access

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 17:50:27Z | *Severity:* **High**

**Introduction:** Public exploit code released earlier this week claims that a local Windows user can gain SYSTEM privileges through the Common Log File System driver. The proof of concept, called SignDrop, targets a log-authentication feature added to the driver last year. It abuses how clfs.sys creates companion files when a privileged process opens a prepared log, using path redirection to take control of...

**Url:** [http://thehackernews.com/2026/11/new-signdrop-zero-day-exploit-turns.html](http://thehackernews.com/2026/11/new-signdrop-zero-day-exploit-turns.html)

---
### Critical Red Hat Quay Flaw Lets Attackers Read and Overwrite All Private Container Images in a Registry

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 16:27:01Z | *Severity:* **Medium**

**Introduction:** A critical flaw in Red Hat Quay allows an attacker who can access a Quay registry to read and overwrite private container images in every repository. Quay enables anonymous access by default, and while it is enabled, the attacker needs no account. When it is off, anyone with a valid account can still exploit the flaw, Red Hat said yesterday. The company has released fixed builds for eight Quay...

**Url:** [http://thehackernews.com/2026/11/critical-red-hat-quay-flaw-lets.html](http://thehackernews.com/2026/11/critical-red-hat-quay-flaw-lets.html)

---
### New Windows SignDrop zero-day gives hackers SYSTEM privileges

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-12 16:04:00Z | *Severity:* **High**

**Introduction:** Security researcher Abdelhamid Naceri (also known as Nightmare Eclipse) has released a new Windows zero-day exploit that can let attackers gain SYSTEM privileges. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/new-windows-signdrop-zero-day-gives-hackers-system-privileges/](https://www.bleepingcomputer.com/news/security/new-windows-signdrop-zero-day-gives-hackers-system-privileges/)

---
### 186 Fake AI Domains Redirect Users to ClickFix Lures, Browser Malware, and Search Hijackers

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 15:15:40Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have found that lookalike domains masquerading as artificial intelligence (AI) tools are being used to serve ClickFix-style lures, browser-hijacking malware, and a set of extensions that hijack user searches. This delivery pattern has been codenamed TypoPrompting by Island. "AI-app lookalikes that turn an attempt to reach a familiar tool into a prompt to verify,...

**Url:** [http://thehackernews.com/2026/11/186-fake-ai-domains-redirect-users-to.html](http://thehackernews.com/2026/11/186-fake-ai-domains-redirect-users-to.html)

---
### Police dismantle Gootloader, CastleRAT, StealC malware infrastructure

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-12 15:07:20Z | *Severity:* **Medium**

**Introduction:** Europol and law enforcement partners from nine countries have seized hundreds of servers and domains used by the Gootloader, CastleRAT, and StealC malware operations. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/police-dismantles-gootloader-castlerat-stealc-malware-infrastructure/](https://www.bleepingcomputer.com/news/security/police-dismantles-gootloader-castlerat-stealc-malware-infrastructure/)

---
### SCKit Malware Turns ScreenConnect Support Sessions Into Potential MSP Attack Paths

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 13:08:28Z | *Severity:* **Critical**

**Introduction:** The ongoing campaign targeting ConnectWise ScreenConnect deployments involves the exploitation of a now-patched critical security flaw in the remote access software, and not a new vulnerability, it has emerged. Blackpoint Cyber's Adversary Pursuit Group (APG), which shared the details with The Hacker News, said the recovered attacker toolkit exploits CVE-2026-84869 (CVSS score: 9.9), an...

**CVEs:** CVE-2026-84869

**Url:** [http://thehackernews.com/2026/11/sckit-malware-targets-screenconnect.html](http://thehackernews.com/2026/11/sckit-malware-targets-screenconnect.html)

---
### Google Cloud Warns Three AMD Turin CPU Flaws Could Leak Data Across Processes in VMs

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 12:09:14Z | *Severity:* **Medium**

**Introduction:** Google Cloud VMs on AMD Turin chips need a guest OS patch and a stop-and-start to protect against three CPU side-channel flaws, Google said this week. The company has already applied mitigations against attacks between VMs, and between VMs and the host. Inside a VM, the flaws may let an attacker with code on the same processor core infer data from other processes or the kernel. The affected...

**Url:** [http://thehackernews.com/2026/11/google-cloud-warns-three-amd-turin-cpu.html](http://thehackernews.com/2026/11/google-cloud-warns-three-amd-turin-cpu.html)

---
### New N-central Exploits Work Against Patched Servers, Enable Root RCE and Windows SYSTEM Access

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 11:51:43Z | *Severity:* **Medium**

**Introduction:** N-able on Thursday said it's investigating a new public disclosure containing claims of additional vulnerabilities in on-premise versions of N-central running version 2026.4.1 HF2. "Based on our initial review, the server issue described depends on a non-default configuration in which the Legacy API is turned on and exposed to the public internet," N-able said in a new advisory. "Legacy API is...

**Url:** [http://thehackernews.com/2026/11/new-n-central-exploits-work-against.html](http://thehackernews.com/2026/11/new-n-central-exploits-work-against.html)

---
### PTC Patches Critical Windchill and FlexPLM Flaw That Could Enable Remote Code Execution

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 11:33:15Z | *Severity:* **Medium**

**Introduction:** PTC has released patches for a new critical vulnerability impacting Windchill and FlexPLM software that, if successfully exploited, could result in remote code execution. The security flaw, tracked as CVE-2026-126325, carries a CVSS v4 score of 9.2 out of a maximum of 10.0. It has been described as a case of improper input validation and deserialization of untrusted data that could result in...

**CVEs:** CVE-2026-126325

**Url:** [http://thehackernews.com/2026/11/ptc-patches-critical-windchill-and.html](http://thehackernews.com/2026/11/ptc-patches-critical-windchill-and.html)

---
### Critical Pre-Auth MongoDB Flaw (CVE-2026-118383) Can Crash Lagging Servers on Failover

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 09:25:00Z | *Severity:* **Medium**

**Introduction:** A critical flaw in MongoDB Server allows an unauthenticated attacker to send two requests that trigger a crash on the database server. The crash occurs only if that server is later chosen to take over as the main server while it still lacks some recent changes. MongoDB, the company that makes the database, released fixed versions earlier this week. The affected servers are members of a replica...

**CVEs:** CVE-2026-118383

**Url:** [http://thehackernews.com/2026/11/critical-pre-auth-mongodb-flaw-cve-2026.html](http://thehackernews.com/2026/11/critical-pre-auth-mongodb-flaw-cve-2026.html)

---
### Node.js Fixes 16 Flaws, Including HTTP/2 Bugs That Crash Servers and Leak Other Connections' Data

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 08:20:37Z | *Severity:* **Medium**

**Introduction:** A flaw fixed in Node.js this week lets unauthenticated clients crash servers that use the runtime's built-in HTTP/2 support on the 24.x and 26.x release lines. A second HTTP/2 flaw can cause a server to send a client pieces of its memory, including responses intended for other connections. Fixed versions were released for all three supported lines: 22.23.5, 24.22.3, and 26.13.1. The crash...

**Url:** [http://thehackernews.com/2026/11/nodejs-fixes-16-flaws-including-http2.html](http://thehackernews.com/2026/11/nodejs-fixes-16-flaws-including-http2.html)

---
### Critical Apache HTTP/2 Flaw Could Let Unauthenticated Attackers Execute Code Remotely

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-12 05:12:26Z | *Severity:* **Medium**

**Introduction:** A critical flaw in Apache HTTP Server's HTTP/2 module, mod_http2, can let a remote attacker run code on the server. Tracked as CVE-2026-119618, it affects versions 2.4.55 through 2.4.70 and is fixed in version 2.4.71, released yesterday. Only servers with HTTP/2 enabled are affected, according to Red Hat, which ships the server as part of Red Hat Enterprise Linux. An attacker who can reach the...

**CVEs:** CVE-2026-119618

**Url:** [http://thehackernews.com/2026/11/critical-apache-http2-flaw-could-let.html](http://thehackernews.com/2026/11/critical-apache-http2-flaw-could-let.html)

---
### Who Runs the Ransomware Group Qilin?

*Source:* **Krebs on Security** | *Published (UTC):* 2026-11-11 18:06:01Z | *Severity:* **Medium**

**Introduction:** The cybercrime group Qilin has emerged as the world's most active ransomware affiliate program, claiming at least 365 victim organizations in the past three months alone. But even top Russian hackers make operational security mistakes, and the administrator of Qilin has made a few key missteps over the last decade that all point to a 36-year-old man living in St. Petersburg, Russia...

**Url:** [https://krebsonsecurity.com/2026/11/who-runs-the-ransomware-group-qilin/](https://krebsonsecurity.com/2026/11/who-runs-the-ransomware-group-qilin/)

---
### Maersk confirms data breach as WhiteArmor ransomware demands $5 million

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-11 16:24:18Z | *Severity:* **Medium**

**Introduction:** Maersk announced that a threat actor gained unauthorized access to a local legacy system inherited through an earlier acquisition and extracted data from it. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/maersk-confirms-data-breach-as-whitearmor-ransomware-demands-5-million/](https://www.bleepingcomputer.com/news/security/maersk-confirms-data-breach-as-whitearmor-ransomware-demands-5-million/)

---
### Critical Zoom Workplace Flaw Could Allow Unauthenticated Remote Privilege Escalation

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-11 16:12:46Z | *Severity:* **Critical**

**Introduction:** Zoom has released software updates to address two security flaws impacting Zoom Workplace for Windows, including a critical bug that could result in privilege escalation on affected systems. The vulnerabilities are listed below - CVE-2026-108186 (CVSS score: 9.6) - An improper input validation vulnerability that could allow an unauthenticated user to conduct an escalation of privilege via...

**CVEs:** CVE-2026-108186

**Url:** [http://thehackernews.com/2026/11/critical-zoom-workplace-flaw-could.html](http://thehackernews.com/2026/11/critical-zoom-workplace-flaw-could.html)

---
### Hackers Target Qlik Sense Servers With Reverse Shells, Stage ActiveMQ and Veeam Exploits

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-11 14:01:00Z | *Severity:* **Medium**

**Introduction:** Threat actors have been observed targeting Qlik Sense servers to unsuccessfully deliver PowerShell reverse shell commands against multiple environments in October 2026. Cynet's CyOps and Research teams said they identified the suspicious activity in October 2026 against several E.U.-based customers within a narrow window of just over three minutes. The activity has been found to share some...

**Url:** [http://thehackernews.com/2026/11/hackers-target-qlik-sense-servers-with.html](http://thehackernews.com/2026/11/hackers-target-qlik-sense-servers-with.html)

---
### N-able releases security hotfixes for zero-day vulnerabilities

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-11 12:32:27Z | *Severity:* **High**

**Introduction:** N-able released hotfixes to address zero-day bugs affecting its N-central remote monitoring and management (RMM) platform, which were publicly disclosed over the weekend and forced it to take vulnerable hosted environments offline. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/n-able-releases-security-hotfixes-for-zero-day-vulnerabilities/](https://www.bleepingcomputer.com/news/security/n-able-releases-security-hotfixes-for-zero-day-vulnerabilities/)

---
### Over 35,000 Grok-Built Apps Exposed Online, Some Leaking Confidential Data and Passwords

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-11 12:19:40Z | *Severity:* **Medium**

**Introduction:** Of the 37,571 Grok-built apps that security company Claroc found online, 35,578 were open to anyone without a sign-in, the researchers said yesterday. They included 24 apps built by staff at the social network X and at SpaceXSI, the company that makes the Grok AI assistant. Most of the open apps were games, landing pages, and calculators, but about 1 in 10 contained internal business or...

**Url:** [http://thehackernews.com/2026/11/over-35000-grok-built-apps-exposed.html](http://thehackernews.com/2026/11/over-35000-grok-built-apps-exposed.html)

---
### CISA flags Cisco BroadWorks flaw as actively exploited in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-11 10:12:08Z | *Severity:* **High**

**Introduction:** The US Cybersecurity and Infrastructure Security Agency (CISA) warned on Tuesday that hackers are now exploiting a high-severity Cisco BroadWorks vulnerability in attacks. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/cisa-flags-cisco-broadworks-flaw-as-actively-exploited-in-attacks/](https://www.bleepingcomputer.com/news/security/cisa-flags-cisco-broadworks-flaw-as-actively-exploited-in-attacks/)

---
### Microsoft Patches 1,259 Flaws, Including Exploited Outlook Bug That May Expose NTLMv2 Hashes

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-11 08:17:53Z | *Severity:* **Medium**

**Introduction:** Microsoft on Tuesday released patches for a total of 1,259 vulnerabilities spanning its software portfolio, the second consecutive month where the patch volume has exceeded 1,000 flaws. These cover 726 flaws in Windows, 174 in Office, 61 in Developer Tools, 59 in SQL Server, 53 in Developer Tools, and 27 in SharePoint Server. The patches also include 165 non-Microsoft-issued CVE identifiers...

**Url:** [http://thehackernews.com/2026/11/microsoft-patches-1259-flaws-including.html](http://thehackernews.com/2026/11/microsoft-patches-1259-flaws-including.html)

---
### Cisco BroadWorks and Openwave Flaws Actively Exploited Despite Available Patches

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-11 06:04:02Z | *Severity:* **High**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) Tuesday added two security flaws impacting Cisco BroadWorks and Openwave Messaging Webtop Media Transcoder to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. Details of the vulnerabilities are below - CVE-2026-20320 (CVSS score: 7.5) - An improper restriction of XML external entity...

**CVEs:** CVE-2026-20320

**Url:** [http://thehackernews.com/2026/11/cisco-broadworks-and-openwave-flaws.html](http://thehackernews.com/2026/11/cisco-broadworks-and-openwave-flaws.html)

---
### Hackers exploit trusted AWS access to breach multiple cloud environments

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 19:31:11Z | *Severity:* **Medium**

**Introduction:** A threat actor used compromised identity and access management (IAM) credentials for a Qubole big data platform's AWS account to access and exfiltrate data from multiple customers' AWS environments. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-exploit-trusted-aws-access-to-breach-multiple-cloud-environments/](https://www.bleepingcomputer.com/news/security/hackers-exploit-trusted-aws-access-to-breach-multiple-cloud-environments/)

---
### SGLang RCE Exploit Breaches NEAR AI, Steals Data From 18 Agents and About 100 Users

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 19:19:39Z | *Severity:* **Medium**

**Introduction:** An attacker exploited a remote code execution flaw in SGLang, an open-source inference engine, and ran code on one of NEAR AI's inference servers last Sunday. The attacker could also have seen requests being processed on that server that day, including requests sent in confidential mode, the company said earlier this week. That mode processes requests inside a trusted execution environment (TEE...

**Url:** [http://thehackernews.com/2026/11/sglang-rce-exploit-breaches-near-ai.html](http://thehackernews.com/2026/11/sglang-rce-exploit-breaches-near-ai.html)

---
### Microsoft November 2026 Patch Tuesday fixes 1,235 flaws, Outlook zero-day

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 19:07:36Z | *Severity:* **High**

**Introduction:** Today is Microsoft's November 2026 Patch Tuesday, with security updates addressing a record-breaking 1,235 flaws, including one actively exploited Microsoft Outlook zero-day vulnerability. [...]...

**Url:** [https://www.bleepingcomputer.com/news/microsoft/microsoft-november-2026-patch-tuesday-fixes-1-235-flaws-outlook-zero-day/](https://www.bleepingcomputer.com/news/microsoft/microsoft-november-2026-patch-tuesday-fixes-1-235-flaws-outlook-zero-day/)

---
### AI Coding Agents Leak Thousands of Secrets to GitHub

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-10 18:46:22Z | *Severity:* **Medium**

**Introduction:** A command in Claude Code inadvertently saves files with credentials and other sensitive data to public Git repositories, creating security gaps for organizations...

**Url:** [https://www.darkreading.com/cyber-risk/ai-coding-agents-leak-secrets-github](https://www.darkreading.com/cyber-risk/ai-coding-agents-leak-secrets-github)

---
### Hackers Exploit Critical Xen Orchestra Auth Bypass Flaw to Gain Admin Access

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 18:12:21Z | *Severity:* **High**

**Introduction:** French software company Vates VMS has warned of a critical security vulnerability in Xen Orchestra that it said is being actively exploited in the wild. The authentication bypass flaw, which does not yet have a CVE identifier, is tracked as VSA-2026-062. "REST cookie parsing turns authenticationToken=j:%7B%7D into {}," Vates VMS said in an alert. "REST authentication passes that object to the...

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-critical-xen-orchestra.html](http://thehackernews.com/2026/11/hackers-exploit-critical-xen-orchestra.html)

---
### Three China-Nexus Espionage Campaigns Linked Through Sparrow Malware Ecosystem

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 17:43:23Z | *Severity:* **Medium**

**Introduction:** Three distinct threat activity clusters with shared infrastructure and malware code similarities have been observed targeting telecommunications providers, government organizations, military entities, research institutions, and critical infrastructure across Latin America, Asia, and Europe over the past year. Check Point Research is tracking the clusters under the names SilentDelivery,...

**Url:** [http://thehackernews.com/2026/11/three-china-nexus-espionage-campaigns.html](http://thehackernews.com/2026/11/three-china-nexus-espionage-campaigns.html)

---
### Critical Xen Orchestra auth bypass flaw exploited to hijack VM servers

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 16:17:16Z | *Severity:* **High**

**Introduction:** A critical authentication bypass vulnerability in Xen Orchestra is being actively exploited in attacks that could grant administrator privileges and allow takeover of XCP-ng virtualization hosts. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/critical-xen-orchestra-auth-bypass-flaw-exploited-to-hijack-vm-servers/](https://www.bleepingcomputer.com/news/security/critical-xen-orchestra-auth-bypass-flaw-exploited-to-hijack-vm-servers/)

---
### Attackers Exploit AhsayCBS Flaws to Deploy Sandbox-Evading Python Backdoor

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 16:00:55Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have disclosed details of an attack that exploited two now-patched vulnerabilities in AhsayCBS to deliver a Python-based implant. The activity, observed by Huntress in early October 2026, involves the exploitation of a chain comprising CVE-2026-105133 and CVE-2026-105134 to bypass authentication and execute arbitrary commands on affected systems. Patches for the two...

**CVEs:** CVE-2026-105133, CVE-2026-105134

**Url:** [http://thehackernews.com/2026/11/attackers-exploit-ahsaycbs-flaws-to.html](http://thehackernews.com/2026/11/attackers-exploit-ahsaycbs-flaws-to.html)

---
### Binance warns of iOS flaw that could leak crypto wallet secrets

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 15:59:19Z | *Severity:* **Medium**

**Introduction:** Binance is warning about a vulnerability in Apple's iOS 26.7.1, 27.0.1, and 27.2 that could allow third-party apps to read private files stored by other apps, including cryptocurrency seed phrases, secret keys, and login credentials. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/binance-warns-of-ios-flaw-that-could-leak-crypto-wallet-secrets/](https://www.bleepingcomputer.com/news/security/binance-warns-of-ios-flaw-that-could-leak-crypto-wallet-secrets/)

---
### Ransomware recovery is now a client retention metric

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 15:01:11Z | *Severity:* **Medium**

**Introduction:** Recovering from ransomware doesn't guarantee an MSP will retain its clients, especially when delays, poor communication, and unexpected costs undermine trust. Kaseya examines how disconnected recovery tools create these problems and how integrated workflows can improve response times, transparency, and client retention. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/ransomware-recovery-is-now-a-client-retention-metric/](https://www.bleepingcomputer.com/news/security/ransomware-recovery-is-now-a-client-retention-metric/)

---
### AI Makes Reverse Engineering Mainstream Software &amp; Malware Far Easier

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-10 13:00:00Z | *Severity:* **Medium**

**Introduction:** Researchers unpacked, mapped, and recreated complex software and the Turla malware, raising opportunities and concerns for organizations and cybersecurity analysts...

**Url:** [https://www.darkreading.com/application-security/ai-reverse-engineering-apps](https://www.darkreading.com/application-security/ai-reverse-engineering-apps)

---
### CISA Adds Six Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-10 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added six new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-20320 Cisco BroadWorks Improper Restriction of XML External Entity Reference Vulnerability&nbsp; CVE-2026-111560 Barracuda Networks Multiple Products OS Command Injection Vulnerability&nbsp; CVE-2026-111793 Openwave Messaging Limited Webtop Media Transcoder Incorrect Resource Transfer Between Spheres Vulnerability&nbsp; CVE-2026-116606 Barracuda Networks Email Security Gateway (ESG) Authentication Bypass Using an Alternate Path or Channel Vulnerability&nbsp; CVE-2026-124194 Microsoft Office Outlook Missing User Interaction for Potentially Unsafe Action Vulnerability&nbsp; CVE-2026-125350 Google Chromium Use-After-Free Vulnerability&nbsp; These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance.&nbsp;...

**CVEs:** CVE-2026-20320, CVE-2026-111560, CVE-2026-111793, CVE-2026-116606, CVE-2026-124194, CVE-2026-125350

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/10/cisa-adds-six-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/10/cisa-adds-six-known-exploited-vulnerabilities-catalog)

---
### Hackers now exploit critical Barracuda ESG flaws to gain root access

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 10:10:20Z | *Severity:* **Medium**

**Introduction:** Cybersecurity company Barracuda Networks warned that attackers have begun exploiting two recently patched Email Security Gateway (ESG) vulnerabilities that let them run commands with root privileges. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access/](https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access/)

---
### Russian Turla Hackers Use New Cereal Malware to Steal Emails From Government Exchange Servers

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 10:07:29Z | *Severity:* **Medium**

**Introduction:** The Russia-aligned state-sponsored threat actor known as Turla (aka Snake) is wielding a previously undocumented cyber espionage toolset called Cereal that's used to break into victims' Microsoft Exchange servers with an aim to surreptitiously collect emails. According to an ESET report shared with The Hacker News ahead of publication, the sophisticated and modular tool is designed for...

**Url:** [http://thehackernews.com/2026/11/russian-turla-hackers-use-new-cereal.html](http://thehackernews.com/2026/11/russian-turla-hackers-use-new-cereal.html)

---
### Turla hackers use new Cereal malware to spy on govt Exchange servers

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 10:04:32Z | *Severity:* **Medium**

**Introduction:** The Russian state-backed threat group Turla has been using a new malicious toolset called 'Cereal' to intercept emails on Microsoft Exchange servers at government organizations. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/turla-hackers-use-new-ceral-malware-to-spy-on-govt-exchange-servers/](https://www.bleepingcomputer.com/news/security/turla-hackers-use-new-ceral-malware-to-spy-on-govt-exchange-servers/)

---
### SAP Patches Four CVSS 10.0 Flaws, Including Two Enabling Remote Code Execution

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 10:02:40Z | *Severity:* **Medium**

**Introduction:** Four flaws that attackers could exploit without logging in were fixed today as part of SAP's monthly Security Patch Day—the vendor rates all four 10.0, the maximum CVSS score. Three are in the SAP NetWeaver application server, the software SAP systems run on, and one is in the Web Dispatcher, which receives web requests from the internet and passes them on to that server. The flaws in the Web...

**Url:** [http://thehackernews.com/2026/11/sap-patches-four-cvss-100-flaws.html](http://thehackernews.com/2026/11/sap-patches-four-cvss-100-flaws.html)

---
### Google patches eighth Chrome zero-day exploited in attacks this year

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-10 08:51:25Z | *Severity:* **High**

**Introduction:** Google has released emergency security updates to patch a new Chrome vulnerability exploited in zero-day attacks, the eighth such flaw since the start of the year. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/google-patches-eighth-chrome-zero-day-exploited-in-attacks-this-year/](https://www.bleepingcomputer.com/news/security/google-patches-eighth-chrome-zero-day-exploited-in-attacks-this-year/)

---
### Google Issues Chrome Security Update for Eighth Actively Exploited Zero-Day of 2026

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 06:52:54Z | *Severity:* **High**

**Introduction:** Google on Monday released updates to patch nine security vulnerabilities, including one that has come under active exploitation in the wild. The high-severity vulnerability, assigned the CVE identifier CVE-2026-125350 (CVSS score: 8.8), has&nbsp;been described as a use-after-free bug in the XML component. "Use-after-free in XML in Google Chrome prior to 157.0.8103.50 allowed a remote attacker...

**CVEs:** CVE-2026-125350

**Url:** [http://thehackernews.com/2026/11/google-issues-chrome-security-update.html](http://thehackernews.com/2026/11/google-issues-chrome-security-update.html)

---
### N-able Takes N-central Cloud Offline After Researcher Discloses 33 Zero-Days with PoC Exploits

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 06:44:36Z | *Severity:* **High**

**Introduction:** N-able said it has taken N-central Hosted Environments offline and is urging on-premises customers to shut down their servers until further notice following the public disclosure of over 30 vulnerabilities collectively tracked as Able2Shell. "As a precautionary measure, we are temporarily taking our Hosted N-central environment offline while we take the necessary actions to secure the...

**Url:** [http://thehackernews.com/2026/11/n-able-takes-hosted-n-central-offline.html](http://thehackernews.com/2026/11/n-able-takes-hosted-n-central-offline.html)

---
### CISA Warns of Active Exploitation of OpenSSH, GPUStack, FreeSWITCH, and IBM Flaws

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-10 06:31:42Z | *Severity:* **Critical**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Monday added four security flaws impacting GPUStack, SignalWire FreeSwitch, OpenBSD OpenSSH, and IBM Aspera Faspex to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The vulnerabilities are listed below - CVE-2026-123218 (CVSS score: 9.8) - An incorrect authorization vulnerability...

**CVEs:** CVE-2026-123218

**Url:** [http://thehackernews.com/2026/11/cisa-warns-of-active-exploitation-of.html](http://thehackernews.com/2026/11/cisa-warns-of-active-exploitation-of.html)

---
### Vanderbilt University hit in BYOD ransomware attack, data theft claimed

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-09 23:52:12Z | *Severity:* **Medium**

**Introduction:** Vanderbilt University warns it is responding to a cyberattack claimed by the BYOD ransomware gang, which claims to have encrypted the university's databases and stolen sensitive student, employee, and research data. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/vanderbilt-university-hit-in-byod-ransomware-attack-data-theft-claimed/](https://www.bleepingcomputer.com/news/security/vanderbilt-university-hit-in-byod-ransomware-attack-data-theft-claimed/)

---
### N-able takes cloud platform offline after 30+ "zero-days" published

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-09 21:26:25Z | *Severity:* **High**

**Introduction:** N-able has taken its hosted N-central environments offline and urged on-premises customers to shut down their servers after a security researcher publicly disclosed more than 30 alleged zero-day vulnerabilities, including exploits that could let attackers take over vulnerable systems. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/n-able-takes-cloud-platform-offline-after-30-plus-zero-days-published/](https://www.bleepingcomputer.com/news/security/n-able-takes-cloud-platform-offline-after-30-plus-zero-days-published/)

---
### Hackers Exploit Qubole's Trusted AWS Access to Breach Customer Accounts and Steal Data

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-09 17:51:21Z | *Severity:* **Medium**

**Introduction:** An attacker broke into AWS accounts belonging to multiple Qubole customers between October 14 and October 26 and stole stored secrets and data, cloud security company Wiz said today. The attacker used credentials for an AWS account that Qubole's platform uses to reach those customers. How the attacker got those credentials has not been disclosed. Qubole, a data lake platform owned by Idera,...

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-quboles-trusted-aws.html](http://thehackernews.com/2026/11/hackers-exploit-quboles-trusted-aws.html)

---
### Hackers Compromise Ethersphere's bee-js and Swarm Desktop to Deliver Wallet-Stealing Malware

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-09 17:36:28Z | *Severity:* **Medium**

**Introduction:** Attackers used the Ethersphere project's own release automation to publish malicious versions of two of its tools for the Swarm decentralized storage network: bee-js 13.3.0 and Swarm Desktop 0.56.2. Both releases download and run code built to steal the wallet key that Swarm Desktop keeps for its node, along with the stored password that unlocks it. The code is also built to install a backdoor...

**Url:** [http://thehackernews.com/2026/11/hackers-compromise-etherspheres-bee-js.html](http://thehackernews.com/2026/11/hackers-compromise-etherspheres-bee-js.html)

---
### Hackers exploit SSHole OpenSSH flaw to breach Linux systems

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-09 16:04:57Z | *Severity:* **Medium**

**Introduction:** Hackers are actively exploiting the "SSHole" vulnerability (CVE-2026-123158) in OpenSSH to execute commands, steal credentials, and establish persistent access. [...]...

**CVEs:** CVE-2026-123158

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-exploit-sshole-openssh-flaw-to-breach-linux-systems/](https://www.bleepingcomputer.com/news/security/hackers-exploit-sshole-openssh-flaw-to-breach-linux-systems/)

---
### CISA Adds Four Known Exploited Vulnerabilities to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-09 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation.&nbsp; CVE-2026-102895 GPUStack Improper Authentication Vulnerability&nbsp; CVE-2026-116779 SignalWire FreeSwitch Code Injection Vulnerability&nbsp; CVE-2026-123158 OpenBSD OpenSSH Unexpected Status Code or Return Value Vulnerability&nbsp; CVE-2026-123218 IBM Aspera Faspex Incorrect Authorization Vulnerability&nbsp; These types of vulnerabilities are a frequent attack vector for malicious cyber actors and pose significant risks to the federal enterprise.&nbsp; Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied.&nbsp; While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the specified criteria.&nbsp; Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance.&nbsp;...

**CVEs:** CVE-2026-102895, CVE-2026-116779, CVE-2026-123158, CVE-2026-123218

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/09/cisa-adds-four-known-exploited-vulnerabilities-catalog](https://www.cisa.gov/news-events/alerts/2026/11/09/cisa-adds-four-known-exploited-vulnerabilities-catalog)

---
### Web3Auth Flaw Exploited to Steal Keplr Crypto, Provider Empties Other Wallets for Safety

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-09 10:56:25Z | *Severity:* **Medium**

**Introduction:** Some people who set up a Keplr crypto wallet with their Google or Apple account have had money stolen by an attacker. Keplr uses a company called Web3Auth to run that Google and Apple sign-in. The attacker used a security flaw at that company to reach the wallets, both companies said late last week. Web3Auth then used the attacker's own route to empty other at-risk wallets before the attacker...

**Url:** [http://thehackernews.com/2026/11/web3auth-flaw-exploited-to-steal-keplr.html](http://thehackernews.com/2026/11/web3auth-flaw-exploited-to-steal-keplr.html)

---
### CISA Flags SonicWall SonicOS MFA Bypass Flaw Amid Reports of Possible Exploitation

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-09 06:05:24Z | *Severity:* **High**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has added a high-severity vulnerability impacting SonicWall SonicOS to its Known Exploited Vulnerabilities (KEV) catalog, following reports that it said may have been exploited in real-world attacks. The vulnerability, tracked as CVE-2026-19868 (CVSS score: 7.1 / 7.5), has been described as an authentication reinforcement...

**CVEs:** CVE-2026-19868

**Url:** [http://thehackernews.com/2026/11/cisa-flags-sonicwall-sonicos-mfa-bypass.html](http://thehackernews.com/2026/11/cisa-flags-sonicwall-sonicos-mfa-bypass.html)

---
###  CTM360 Exposes Fake Gift Card Scams Exploiting Trusted Brands

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-07 14:10:19Z | *Severity:* **Medium**

**Introduction:** Scammers are impersonating major brands and celebrities to lure consumers into fake gift card giveaways that collect personal information and trigger unwanted subscriptions. CTM360 reveals how these campaigns use deceptive verification steps and affiliate networks to generate revenue without delivering the promised rewards. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/ctm360-exposes-fake-gift-card-scams-exploiting-trusted-brands/](https://www.bleepingcomputer.com/news/security/ctm360-exposes-fake-gift-card-scams-exploiting-trusted-brands/)

---
### SonicWall warns of new SSL-VPN MFA bypass flaw exploited in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-07 00:00:55Z | *Severity:* **Medium**

**Introduction:** SonicWall has released security updates to fix seven vulnerabilities in SonicOS firewalls, including an SSL-VPN authentication bypass flaw exploited in attacks. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-new-ssl-vpn-mfa-bypass-flaw-exploited-in-attacks/](https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-new-ssl-vpn-mfa-bypass-flaw-exploited-in-attacks/)

---
### Installing the Fix for an Exploited WordPress Flaw Can Expose Some Sites One Last Time

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-06 16:08:38Z | *Severity:* **High**

**Introduction:** Some WordPress sites can still be attacked while they install the fix for an actively exploited flaw, according to Umut Bayram, the Picus Security researcher who found it. The update that installs the fix still unpacks its files using the site's old, unpatched code, so an attacker who strikes at the right moment can run code on the server. The researcher advises blocking web access to the...

**Url:** [http://thehackernews.com/2026/11/installing-fix-for-exploited-wordpress.html](http://thehackernews.com/2026/11/installing-fix-for-exploited-wordpress.html)

---
### OpenAI Launches GPT-6 Cyber After AI Helps Find 81 Firefox Flaws, 948 Linux Exploits

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-06 14:58:32Z | *Severity:* **Medium**

**Introduction:** OpenAI on Thursday unveiled GPT‑6 Cyber, which it described as a major step forward in security research that brings together stronger cybersecurity capabilities with a step-change improvement in model alignment. The new model is "more capable at finding and fixing vulnerabilities, and far more reliable staying within the boundaries researchers set," OpenAI said. It has classified the model as...

**Url:** [http://thehackernews.com/2026/11/openai-launches-gpt-6-cyber-after-ai.html](http://thehackernews.com/2026/11/openai-launches-gpt-6-cyber-after-ai.html)

---
### D-Link warns of multiple zero-days in DGS-3130 Series switches

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-06 12:37:22Z | *Severity:* **High**

**Introduction:** D-Link shared mitigation measures for multiple unpatched security flaws affecting DGS-3130 series managed Gigabit stackable switches. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/d-link-warns-of-multiple-zero-days-in-dgs-3130-series-switches/](https://www.bleepingcomputer.com/news/security/d-link-warns-of-multiple-zero-days-in-dgs-3130-series-switches/)

---
### CISA Adds One Known Exploited Vulnerability to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-06 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added one new vulnerability to its&nbsp;Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-19868 SonicWall SonicOS SSLVPN Use of Single-factor Authentication Vulnerability This type of vulnerability is a frequent attack vector for malicious cyber actors and poses significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of&nbsp;KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the&nbsp;specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s&nbsp;KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-19868

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/06/cisa-adds-one-known-exploited-vulnerability-catalog](https://www.cisa.gov/news-events/alerts/2026/11/06/cisa-adds-one-known-exploited-vulnerability-catalog)

---
### UK Warns Its Critical Infrastructure Faces Grave Risk

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-06 09:00:00Z | *Severity:* **Medium**

**Introduction:** Britain's new Labour-led government is making a concerted push to get ahead of the AI risks to its national networks and the industrial complex...

**Url:** [https://www.darkreading.com/cybersecurity-operations/uk-warns-critical-infrastructure-grave-risk](https://www.darkreading.com/cybersecurity-operations/uk-warns-critical-infrastructure-grave-risk)

---
### What We Missed: Knicks Phishing Test Goes Out of Bounds

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-05 21:00:47Z | *Severity:* **Medium**

**Introduction:** In this video conversation, Dark Reading editors discuss some of the news they didn't get a chance to cover, from an ill-conceived phishing simulation to a hacktivist attack on a US government agency...

**Url:** [https://www.darkreading.com/cyber-risk/what-we-missed-knicks-phishing-test-out-of-bounds](https://www.darkreading.com/cyber-risk/what-we-missed-knicks-phishing-test-out-of-bounds)

---
### OpenAI AI Pipeline Generates 948 Linux Root Escalation Exploits in 30-Hour Run

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-05 12:08:54Z | *Severity:* **Medium**

**Introduction:** OpenAI on Wednesday detailed a pipeline that employed an upcoming cyber-focused artificial intelligence (AI) model to validate and patch 948 local privilege escalation vulnerabilities in Linux for $1.2 million in API costs. "Our prototype identified and analyzed 2,308 candidate Linux kernel findings, dynamically reproduced 1,724 vulnerabilities, and produced 948 local privilege escalation (LPE)...

**Url:** [http://thehackernews.com/2026/11/openai-ai-pipeline-generates-948-linux.html](http://thehackernews.com/2026/11/openai-ai-pipeline-generates-948-linux.html)

---
### Zyxel GS1900 Patch Fails to Block Zero-Day Exploit Allowing Root Command Execution

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-05 07:06:33Z | *Severity:* **High**

**Introduction:** Zyxel GS1900 network switches that received the vendor's earlier fix for an actively exploited flaw are still open to the exploit attackers used, researchers at Binarly found. The exploit lets anyone who can reach a switch's web management interface run commands on it without logging in. Zyxel has released new firmware for 10 GS1900 models that closes the hole. The earlier fix is the 2.90...

**Url:** [http://thehackernews.com/2026/11/zyxel-gs1900-patch-fails-to-block-zero.html](http://thehackernews.com/2026/11/zyxel-gs1900-patch-fails-to-block-zero.html)

---
### Hackers Exploit Patched Apple Flaw to Deliver Info-Stealing Malware, CISA Says

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-05 05:17:04Z | *Severity:* **Medium**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Wednesday added a medium-severity security flaw impacting multiple Apple operating systems to its Known Exploited Vulnerabilities (KEV) catalog, following reports of active exploitation. The vulnerability in question is CVE-2024-27834 (CVSS score: 5.5), a case of improper authentication that could allow an attacker with...

**CVEs:** CVE-2024-27834

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-patched-apple-flaw-to.html](http://thehackernews.com/2026/11/hackers-exploit-patched-apple-flaw-to.html)

---
### Critical Rails Bug Threatens to Derail Vulnerable Servers

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-04 21:48:18Z | *Severity:* **Medium**

**Introduction:** An attacker could write arbitrary files and read sensitive files via images uploaded to the Rails Active Storage ImageMagick integration, possibly positioning a threat actor for lateral movement...

**Url:** [https://www.darkreading.com/application-security/critical-rails-bug-derail-vulnerable-servers](https://www.darkreading.com/application-security/critical-rails-bug-derail-vulnerable-servers)

---
### Zyxel fixes zero-day exploited to hack nearly 1,000 network switches

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-04 20:58:19Z | *Severity:* **High**

**Introduction:** Zyxel has patched a zero-day vulnerability in its GS1900 series network switches that hackers exploited to compromise nearly 1,000 devices worldwide and steal configuration files and credentials. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/zyxel-fixes-zero-day-exploited-to-hack-nearly-1-000-network-switches/](https://www.bleepingcomputer.com/news/security/zyxel-fixes-zero-day-exploited-to-hack-nearly-1-000-network-switches/)

---
### NIKKE PC game launcher hacked to spread remote access, data-stealing malware

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-04 16:58:46Z | *Severity:* **Medium**

**Introduction:** The developers of Goddess of Victory: NIKKE have confirmed that hackers tampered with the game's PC launcher scripts in a supply-chain attack, distributing malware capable of stealing credentials and cryptocurrency wallet data. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/nikke-pc-game-launcher-hacked-to-spread-remote-access-data-stealing-malware/](https://www.bleepingcomputer.com/news/security/nikke-pc-game-launcher-hacked-to-spread-remote-access-data-stealing-malware/)

---
### Google Calendar phishing campaign hijacks sessions, bypasses MFA

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-04 15:00:10Z | *Severity:* **Medium**

**Introduction:** A phishing campaign used Google Calendar invites, trusted redirects, and fake login pages to hijack corporate Google sessions and bypass MFA protections. Material Security examines how Operation CloudFire tracked the attacks, blocked malicious messages, and helped take down nearly 900 domains used by the attackers. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/google-calendar-phishing-campaign-hijacks-sessions-bypasses-mfa/](https://www.bleepingcomputer.com/news/security/google-calendar-phishing-campaign-hijacks-sessions-bypasses-mfa/)

---
### APT29-Linked Hackers Hijack Web Analytics Script to Deliver iOS and Android Exploits

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-04 14:27:52Z | *Severity:* **Medium**

**Introduction:** The Russia-linked threat actor known as APT29 is presumed to be behind a large-scale watering hole campaign targeting iOS and Android users through compromised websites, fake domains, and a supply chain attack involving a Ukrainian web analytics service called Plerdy SEO Tracker. "The injected JavaScript code collects browser and device attributes," Sekoia researchers Amaury-Jacques Garçon and...

**Url:** [http://thehackernews.com/2026/11/apt29-linked-hackers-hijack-web.html](http://thehackernews.com/2026/11/apt29-linked-hackers-hijack-web.html)

---
### CISA flags WordPress RCE flaw as actively exploited in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-04 12:11:05Z | *Severity:* **High**

**Introduction:** The US Cybersecurity and Infrastructure Security Agency (CISA) warned federal agencies that attackers have started exploiting a recently patched high-severity WordPress vulnerability in the wild. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/cisa-flags-wordpress-rce-flaw-as-actively-exploited-in-attacks/](https://www.bleepingcomputer.com/news/security/cisa-flags-wordpress-rce-flaw-as-actively-exploited-in-attacks/)

---
### Critical Rails Flaw Lets Attackers Write Server Files via Crafted ImageMagick Uploads

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-04 12:07:04Z | *Severity:* **Medium**

**Introduction:** A critical flaw in Ruby on Rails could allow an unauthenticated attacker to write arbitrary files on an app's server by uploading a crafted file if the app processes uploads using ImageMagick. The Rails project disclosed the flaw in&nbsp;an advisory&nbsp;and fixed it in versions 8.1.4.1 and 8.0.5.2. The flaw is in Active Storage, the part of Rails that handles file uploads. Some apps store...

**Url:** [http://thehackernews.com/2026/11/critical-rails-flaw-lets-attackers.html](http://thehackernews.com/2026/11/critical-rails-flaw-lets-attackers.html)

---
### CISA Adds One Known Exploited Vulnerability to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-04 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added one new vulnerability to its&nbsp;Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2024-27834 Apple Multiple Products Improper Authentication Vulnerability This type of vulnerability is a frequent attack vector for malicious cyber actors and poses significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of&nbsp;KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the&nbsp;specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s&nbsp;KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2024-27834

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/04/cisa-adds-one-known-exploited-vulnerability-catalog](https://www.cisa.gov/news-events/alerts/2026/11/04/cisa-adds-one-known-exploited-vulnerability-catalog)

---
### Hackers use n-day exploits in zero-click attacks on iOS, Android devices

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-04 09:39:54Z | *Severity:* **Medium**

**Introduction:** A large-scale watering hole attack associated with Russian hackers has been targeting iOS and Android users visiting compromised sites or fake ones impersonating legitimate portals. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/hackers-use-n-day-exploits-in-zero-click-attacks-on-ios-android-devices/](https://www.bleepingcomputer.com/news/security/hackers-use-n-day-exploits-in-zero-click-attacks-on-ios-android-devices/)

---
### Google Issues Patches for Critical Android Flaw That Could Allow RCE Without User Interaction

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-04 07:46:15Z | *Severity:* **Medium**

**Introduction:** A critical Android flaw could allow an attacker to run code on a phone without any user action remotely, Google said in its&nbsp;November security bulletin. The flaw, CVE-2026-58868, affects Android 14 through 17. Phones get the fix with security patch level 2026-11-01 or later, which phone makers and carriers send on their own schedules. As of November 4, Google's bulletin did not report...

**CVEs:** CVE-2026-58868

**Url:** [http://thehackernews.com/2026/11/google-patches-critical-android-flaw.html](http://thehackernews.com/2026/11/google-patches-critical-android-flaw.html)

---
### CISA Confirms Hackers Exploiting WordPress Core Flaw During Software Upgrades

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-04 05:43:11Z | *Severity:* **High**

**Introduction:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has added a security flaw in WordPress Core to the Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The high-severity vulnerability, tracked as CVE-2026-119977 (CVSS score: 8.1), is a case of Time-of-check Time-of-use (TOCTOU) race condition that could be exploited to achieve arbitrary code...

**CVEs:** CVE-2026-119977

**Url:** [http://thehackernews.com/2026/11/cisa-confirms-hackers-exploiting.html](http://thehackernews.com/2026/11/cisa-confirms-hackers-exploiting.html)

---
### Philippine Migrant Worker Data Likely Leaked in 69GB Government Breach

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-04 02:00:00Z | *Severity:* **Medium**

**Introduction:** An unknown operator appears to have exfiltrated SQL Server backups from the Philippine Overseas Employment Administration in under a half hour...

**Url:** [https://www.darkreading.com/cyberattacks-data-breaches/philippine-migrant-worker-data-69gb-government-breach](https://www.darkreading.com/cyberattacks-data-breaches/philippine-migrant-worker-data-69gb-government-breach)

---
### Phishing-Resistant Isn't Enough; Yubico Takes Aim at Identity-Verification Gap

*Source:* **Dark Reading** | *Published (UTC):* 2026-11-04 01:05:40Z | *Severity:* **Medium**

**Introduction:** The new YubiID service bridges identity verification with credential enrollment and recovery across existing identity platforms, closing a phishing-resistant authentication gap. Plus: post-quantum YubiKey beta...

**Url:** [https://www.darkreading.com/identity-access-management-security/beyond-phishing-resistant-yubico-identity-verification-gap](https://www.darkreading.com/identity-access-management-security/beyond-phishing-resistant-yubico-identity-verification-gap)

---
### Barracuda warns of critical flaws allowing root access to devices

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-03 15:06:16Z | *Severity:* **Medium**

**Introduction:** Cybersecurity company Barracuda Networks warned customers to patch two vulnerabilities that can let attackers run commands with root privileges. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/barracuda-warns-of-critical-flaws-allowing-root-access-to-devices/](https://www.bleepingcomputer.com/news/security/barracuda-warns-of-critical-flaws-allowing-root-access-to-devices/)

---
### UK school estate hit by 3AM ransomware in suspected AI-assisted attack

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-03 14:00:00Z | *Severity:* **Medium**

**Introduction:** A 3AM ransomware affiliate targeted a school estate in the UK and successfully encrypted around 37 of nearly 50 machines reached from an unmanaged host. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/uk-school-estate-hit-by-3am-ransomware-in-suspected-ai-assisted-attack/](https://www.bleepingcomputer.com/news/security/uk-school-estate-hit-by-3am-ransomware-in-suspected-ai-assisted-attack/)

---
### CISA Adds One Known Exploited Vulnerability to Catalog

*Source:* **CISA Advisories** | *Published (UTC):* 2026-11-03 12:00:00Z | *Severity:* **Medium**

**Introduction:** CISA has added one new vulnerability to its&nbsp;Known Exploited Vulnerabilities (KEV) Catalog, based on evidence of active exploitation. CVE-2026-119977 WordPress Core Time-of-check Time-of-use (TOCTOU) Race Condition Vulnerability This type of vulnerability is a frequent attack vector for malicious cyber actors and poses significant risks to the federal enterprise. Binding Operational Directive (BOD) 26-04: Prioritizing Security Updates Based on Risk establishes vulnerability management requirements for Federal Civilian Executive Branch (FCEB) agencies. BOD 26-04 reinforces the importance of the KEV Catalog and requires federal agencies to prioritize rapid remediation of high-risk vulnerabilities, specifically those identified by Common Vulnerabilities and Exposures (CVEs) listed in CISA’s KEV Catalog on publicly exposed assets that grant total control of the asset post-exploitation, while deferring action for lower-risk vulnerabilities. BOD 26-04 further establishes basic expectations for when agencies must check whether threat actors compromised the system before the patch was applied. While BOD 26-04 applies only to FCEB agencies, CISA encourages all organizations to adopt risk-based vulnerability management and prioritize remediation of&nbsp;KEV Catalog vulnerabilities. CISA will continue to add vulnerabilities to the catalog that meet the&nbsp;specified criteria. Aware of an exploited vulnerability not currently listed in the KEV Catalog? Submit it for potential addition through CISA’s&nbsp;KEV Nomination Form. Potential KEV additions must have a CVE ID, evidence of exploitation, and clear mitigation guidance...

**CVEs:** CVE-2026-119977

**Url:** [https://www.cisa.gov/news-events/alerts/2026/11/03/cisa-adds-one-known-exploited-vulnerability-catalog](https://www.cisa.gov/news-events/alerts/2026/11/03/cisa-adds-one-known-exploited-vulnerability-catalog)

---
### Russia-Aligned Gorbag Hackers Exploit WinRAR Flaw to Deploy Data-Stealing Malware

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-03 11:00:45Z | *Severity:* **Medium**

**Introduction:** A Russia-aligned threat actor known as Gorbag has been observed using simple information stealer malware in attacks targeting Ukrainian organizations. "Active since at least February 2025, the group has focused exclusively on Ukrainian targets, with a clear preference for law enforcement and justice entities, local administrations near the front line, and the defense sector," ESET researcher...

**Url:** [http://thehackernews.com/2026/11/russia-aligned-gorbag-hackers-exploit.html](http://thehackernews.com/2026/11/russia-aligned-gorbag-hackers-exploit.html)

---
### Hackers Exploit BTCPay Server Flaw to Steal Bitcoin and Litecoin From Hot Wallets

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-03 08:31:48Z | *Severity:* **Medium**

**Introduction:** BTCPay Server, a self-hosted, open-source cryptocurrency payment processor, has urged users to install the latest version of its software in response to reports of Bitcoin and Litecoin being stolen from hot wallets on instances running older versions. "Our investigation found that these attacks targeted servers running BTCPay Server 2.4.1 (released on 23 July 2026) or earlier," BTCPay Server...

**Url:** [http://thehackernews.com/2026/11/hackers-exploit-btcpay-server-flaw-to.html](http://thehackernews.com/2026/11/hackers-exploit-btcpay-server-flaw-to.html)

---
### Synology NAS Devices Targeted in Ransomware Attacks Exploiting Patched DSM Flaw

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-03 07:43:07Z | *Severity:* **Medium**

**Introduction:** Synology is urging customers to update the DiskStation Manager (DSM) software powering its Network Attached Storage (NAS) devices following ransomware attacks. The Taiwanese vendor said it observed threat actors exploiting a vulnerability patched in December 2024 to target devices running outdated versions of DSM. "These attacks aim to encrypt data and extort ransom," it said in a statement...

**Url:** [http://thehackernews.com/2026/11/synology-nas-devices-targeted-in.html](http://thehackernews.com/2026/11/synology-nas-devices-targeted-in.html)

---
### Attackers Exploit Critical Siemens IoT2050 Flaw to Plant Remote Command Backdoors

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-03 05:34:41Z | *Severity:* **Critical**

**Introduction:** A maximum-severity security flaw impacting Siemens SIMATIC IoT2050 Advanced devices has come under active exploitation, VulnCheck has revealed. The vulnerability, tracked as CVE-2026-58115 (CVSS score: 10.0), is a case of missing authentication for a critical function that could be exploited by an unauthenticated remote attacker to run arbitrary code. "SIMATIC IoT2050 Advanced devices running...

**CVEs:** CVE-2026-58115

**Url:** [http://thehackernews.com/2026/11/attackers-exploit-critical-siemens.html](http://thehackernews.com/2026/11/attackers-exploit-critical-siemens.html)

---
### Google disrupts million-device XCPE Android malware botnet, bans TV box maker

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-02 18:16:34Z | *Severity:* **Medium**

**Introduction:** Google and industry partners have dismantled the XCPE malware botnet consisting of more than 1.3 million Android TV streaming TV boxes that Google says its manufacturer intentionally infected with malware to generate revenue through cybercrime activities. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/google-disrupts-million-device-xcpe-android-malware-botnet-bans-tv-box-maker/](https://www.bleepingcomputer.com/news/security/google-disrupts-million-device-xcpe-android-malware-botnet-bans-tv-box-maker/)

---
### Critical Langflow Flaws Could Let Unauthenticated Attackers Run Code on Servers

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-02 11:50:00Z | *Severity:* **Medium**

**Introduction:** Two critical flaws in Langflow could let a remote attacker with no account bypass authentication or run arbitrary code,&nbsp;IBM said last week. Langflow is an open-source tool for building AI agents and workflows, and&nbsp;its vulnerability reports go to IBM. Every release from 1.0.0 through 1.12.8 has the flaws, and the only fix is version 1.13.0. Neither flaw is in CISA's&nbsp;Known...

**Url:** [http://thehackernews.com/2026/11/critical-langflow-flaws-could-let.html](http://thehackernews.com/2026/11/critical-langflow-flaws-could-let.html)

---
### Synology warns of C3RB3R ransomware attacks targeting NAS devices

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-02 11:28:42Z | *Severity:* **Medium**

**Introduction:** Taiwanese network-attached storage (NAS) appliance maker Synology warned customers to update their devices immediately due to a surge in C3RB3r ransomware attacks. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/synology-warns-customers-of-ongoing-c3rb3r-ransomware-attacks/](https://www.bleepingcomputer.com/news/security/synology-warns-customers-of-ongoing-c3rb3r-ransomware-attacks/)

---
### Ivanti patches two more Connect Secure zero-days chained in attacks

*Source:* **BleepingComputer** | *Published (UTC):* 2026-11-02 09:33:26Z | *Severity:* **High**

**Introduction:** Ivanti released security updates to patch two more Connect Secure (ICS) remote access gateway flaws that have been chained in zero-day attacks since at least October 1. [...]...

**Url:** [https://www.bleepingcomputer.com/news/security/ivanti-patches-two-more-connect-secure-zero-days-chained-in-attacks/](https://www.bleepingcomputer.com/news/security/ivanti-patches-two-more-connect-secure-zero-days-chained-in-attacks/)

---
### CVSS 10.0 LXD, MicroCloud Flaw Lets Attackers Impersonate Trusted Clients Without a Private Key

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-01 08:51:31Z | *Severity:* **Medium**

**Introduction:** A critical flaw in Canonical's LXD and MicroCloud let an attacker log in as a trusted client without holding that client's private key. To do it, the attacker had to reach their HTTPS API over the network and have the trusted client's public certificate. Once in, the attacker would act as that client, with access to the cluster and its virtual machines. If the impersonated account is...

**Url:** [http://thehackernews.com/2026/11/critical-lxd-and-microcloud-flaw-cvss.html](http://thehackernews.com/2026/11/critical-lxd-and-microcloud-flaw-cvss.html)

---
### NetamLoader Malware Targets Government Windows 10 Systems in Asia via .NET Injection

*Source:* **The Hacker News** | *Published (UTC):* 2026-11-01 07:02:58Z | *Severity:* **Medium**

**Introduction:** Cybersecurity researchers have disclosed details of what has been described as a "highly sophisticated infection chain" targeting government organizations in Asia. The activity, detailed by Kaspersky this week, targeted a custom Windows 10 build used exclusively by government entities in Asia and involves the deployment of a previously undocumented .NET assembly-loading framework codenamed...

**Url:** [http://thehackernews.com/2026/11/netamloader-malware-targets-government.html](http://thehackernews.com/2026/11/netamloader-malware-targets-government.html)

