Burp Intruder is a tool for automating customized attacks against web applications. It enables you to configure attacks that send the same HTTP request over and over again, inserting different payloads into predefined positions each time.
<br><br>

**Step 1: I opened Burp Suite and navigated to Burps built in browser. I typed 'http://\<Target IP\>/admin' in the browser with intercept on.**                                                                                                                                        
 
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/7f01a245-6685-4aba-9a58-7e032098e0fb" />
<br><br>

**Step 2:  I right clicked on the request and selected 'Send to Intruder.'**

<img width="600" height="420" alt="image" src="https://github.com/user-attachments/assets/a69285e9-aee0-4426-803b-94c72657ed84" />
<br><br>

**Step 3: I navigate to Burp Intruder and create a payload position right after the admin directory. I add the .html suffix manually at the end of the payload position to ensure the file I search for is an html.**

<img width="532" height="478" alt="image" src="https://github.com/user-attachments/assets/761d0c82-6ac5-4493-bec6-cbf8b20cb64a" />
<br><br>

**Step 4: I scroll down to the payload configurations and load /opt/useful/seclists/Discovery/Web-Content/common.txt as my wordlist.**

<img width="640" height="385" alt="image" src="https://github.com/user-attachments/assets/4ea766c6-da25-4b9f-bfcd-a36912695db5" />
<br><br>

**Step 5: I navigate to settings and scroll down to Grep - Match. I clear all the flags in Grep - Match and add '200 OK.'**

<img width="638" height="473" alt="image" src="https://github.com/user-attachments/assets/3d021331-9ab5-4088-9408-4527bc6a1eb0" />
<br><br>

**Step 6: I ran the attack and found the flag in '2010.html'**

<img width="1140" height="722" alt="image" src="https://github.com/user-attachments/assets/08ee4899-773b-4391-8c75-5d2d3ccc1037" />





