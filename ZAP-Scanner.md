def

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
<br><br>
**Step 1:** I start by opening ZAP's configured browser and navigating to 'http://\<Target IP>\/' with ZAP's intercept on.

<img width="798" height="460" alt="image" src="https://github.com/user-attachments/assets/4cd7c58a-a37a-44cd-b1f8-98b262cf8534" />
<br><br>

Step 2: Next I 'Step' all of the requests and navigate to History. I right-clicked the first request and selected Attack>Spider.

<img width="1103" height="806" alt="image" src="https://github.com/user-attachments/assets/c50ab79b-b5f6-40ae-bc57-ccb9603b2915" />
<br><br>

Step 3: I finished up my Spider scan which mapped out the website and tested for vulnerabilities.

<img width="1103" height="806" alt="image" src="https://github.com/user-attachments/assets/25c7f050-170a-42b7-a20f-ce51c9030373" />
<br><br>

**Step 4:** I right-click on the same request and selected Attack>Active Scan.

<img width="1491" height="867" alt="image" src="https://github.com/user-attachments/assets/f2305caa-684e-4ec4-ab62-e667358add8c" />
<br><br>

**Step 5:** I run an Active Scan before navigating to Alerts and finding two high severity alerts: 

<img width="517" height="242" alt="image" src="https://github.com/user-attachments/assets/e8bbfa41-6ebc-407b-ad43-2c54a203de5c" />


