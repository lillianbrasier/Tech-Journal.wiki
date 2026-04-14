**Burp Scanner:** A Pro-Only tool that can be used to scan for a variety of web vulnerabilities.
<br><br>
**Proxy History Scan:** In Proxy History we can right-click on a specific request and select 'Scan' to configure the scan before its run, or if we'd rather quickly start a scan we can select 'Passive/Active Scan' to be run with default configurations.
<br><br>
**New Scan on specific targets:** In the Dashboard tab we can select 'New Scan' which opens a new window for configuring the new scan on a set of custom targets.
<br><br>
**Crawl and Audit Option:** perform two types of scans: A Passive Vulnerability Scan and an Active Vulnerability Scan
<br><br>
**A Web Crawler:** Maps out a website by accessing any links found in its pages, accessing any forms, and examining any requests it makes. Here, we get a look at all publicly accessible data in a single place.
<br><br>
**A Crawl scan:** Only follows and maps links found in the page we specified, and any pages found on it. It does not perform a fuzzing scan to identify pages that are never referenced (however that can be done using Burp Intruder or Content Discovery, and then added to scope).
<br><br>
**Passive Vulnerability Scan:** Tries to identify potential vulnerabilities by analyzing the source of pages of previously visited in the target/scope without sending any new requests. A level of Confidence for each identified vulnerability is provided by the Burp Scanner. To start a Passive Scan right-click on a target in (Target>Site map) or a request in Burp Proxy History and select 'Do passive scan' or 'Passively scan this target'. 
<br><br>
Active Vulnerability Scan: 
  1. It starts by running a Crawl and a web fuzzer (like dirbuster/ffuf) to identify all possible pages
  2. It runs a Passive Scan on all identified pages
  3. It checks each of the identified vulnerabilities from the Passive Scan and sends requests to verify them
  4. It performs a JavaScript analysis to identify further potential vulnerabilities
  5. It fuzzes various identified insertion points and parameters to look for common vulnerabilities like XSS, Command Injection, SQL Injection, and other common web vulnerabilities



 