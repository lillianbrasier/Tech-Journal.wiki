The ZAP Fuzzer is a Zed Attack Proxy (ZAP) tool designed for manual security testing, enabling users to send large volumes of unexpected, invalid, or randomized data (payloads) to web application parameters to identify vulnerabilities like SQL injection, cross-site scripting (XSS), or authentication flaws.
<br><br>

**Step 1: I opened ZAP and navigated to ZAP's browser before typing http://\<Target IP\>/skills with intercept on.**

<img width="530" height="377" alt="image" src="https://github.com/user-attachments/assets/c65d02a5-0e00-4b04-a88d-31fcd429c56d" />
<br><br>

**Step 2: I clicked the 'Step' in ZAP before navigating to 'History' and finding the request and received session cookie. I right clicked the request and Attack>Fuzz.**

<img width="900" height="550" alt="image" src="https://github.com/user-attachments/assets/bba694e5-e982-4d70-af8e-49626db8f9e5" />
<br><br>

**Step 3: I select the cookie and click 'Add' to add a payload. I add the wordlist located at /usr/share/seclists/Usernames/top-usernames-shortlist.txt as the payload. This wordlist contains a list of usernames.**

<img width="800" height="580" alt="image" src="https://github.com/user-attachments/assets/4a014d81-4ffe-41b5-be23-844698828095" />
<br><br>

**Step 4: I add the processor type as 'MD5 Hash' because the cookie was generated using MD5 Hash.**

<img width="800" height="580" alt="image" src="https://github.com/user-attachments/assets/41c8d311-f977-4ed9-964f-07a4e8b78221" />
<br><br>

**Step 5: I run the attack and look for a response with a longer byte size.**

<img width="800" height="480" alt="image" src="https://github.com/user-attachments/assets/9e580369-cc3d-4e5e-9a55-4e8d7bbef28f" />



