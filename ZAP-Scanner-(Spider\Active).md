OWASP ZAP (Zed Attack Proxy) Spider and Active Scanner are automated tools for web application security testing. The Spider discovers resources (URLs) on a site by crawling links, while the Active Scan crawls, then actively sends malicious payloads to discover vulnerabilities.
<br><br>

**ZAP Spider:** Used to automatically crawl web applications, discovering new URLs, links, and resources to map the site's structure for security testing. To start a Spider scan on any website, we can locate a request from our History tab and select (Attack>Spider) from the right-click menu.
  * **Scope:** The Scope is the set of URLs ZAP will test if we start a generic scan, and it can be customized by us to scan multiple websites and URLs. ZAP may tell us that the current website is not in our scope, and will ask us to automatically add it to the scope before starting the scan.

**Sites Tree:** Should show us an expandable tree-list view of all identified websites and their sub-directories.
<br><br>
**Ajax Spider**: The difference between this and the normal scanner is that Ajax Spider also tries to identify links requested through JavaScript AJAX requests, which may be running on the page even after it loads

**Alerts tab:** Is on the main ZAP UI and shows all identified issues from the scan. If we click on any alert, ZAP will show us its details and the pages it was found on.
<br><br>
**Passive Scanner:** As ZAP Spider runs and makes requests to various endpoints, it is automatically running its passive scanner on each response to see if it can identify potential issues from the source code, like missing security headers or DOM-based XSS vulnerabilities.
<br><br> 
**Active Scanner:** The Active Scan button on the right pane will start an active scan on all identified pages. The scan will try various types of attacks against all identified pages and HTTP parameters to identify as many vulnerabilities as it can. 
<br><br> 
**Reporting:** we can generate a report with all of the findings identified by ZAP through its various scans. To do so, we can select (Report>Generate HTML Report) from the top bar, which would prompt us for the save location to save the report.
<br><br>

### **I ran ZAP Scanner on a target to identify directories and potential vulnerabilities.**

**Step 1:** I start by opening ZAP's configured browser and navigating to 'http://\<Target IP>\/' with ZAP's intercept on.

<img width="443" height="190" alt="image" src="https://github.com/user-attachments/assets/c4ebee2f-483a-49fc-a1d1-43c6171ff03b" />
<br><br>

**Step 2:** Next I 'Step' all of the requests and navigate to History. I right-clicked on the first request and selected Attack>Spider.

<img width="740" height="567" alt="image" src="https://github.com/user-attachments/assets/1aff8449-b73b-44cd-b891-df8cb7ac311f" />
<br><br>

**Step 3:** I finished up my Spider scan which mapped out the website and tested for vulnerabilities.

<img width="635" height="327" alt="image" src="https://github.com/user-attachments/assets/c8954ead-8ece-4a73-a72d-5d33c2bead0b" />
<br><br>

**Step 4:** I right-click on the website under Sites and selected Attack>Active Scan.

<img width="800" height="595" alt="image" src="https://github.com/user-attachments/assets/d2042ade-a99e-4f73-99b9-6bcad4fd8c6f" />
<br><br>

**Step 5:** I run an Active Scan before navigating to Alerts and finding three high severity alerts. I select the Remote OS Command Injection and take a look at the URL: 

<img width="800" height="627" alt="image" src="https://github.com/user-attachments/assets/307a2eee-d99c-400b-8868-430cce0b97ab" />
<br><br>

**Step 6:** I copy and past the URL into a web browser. I change the command to cat /flag.txt and get the flag.

<img width="821" height="443" alt="image" src="https://github.com/user-attachments/assets/4bf74825-dd73-499a-8f8a-0aeedf4c169f" />
