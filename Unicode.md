Unicode is an encoding standard recognized nationally. It now has a list of more than a 100,000 characters, covering everything you could possibly want to write in any language: English characters, Arabic characters, Japanese characters, Korean characters, etc. Each character is assigned its own number (100,000+ characters to 100,000 numbers). They have not chosen binary digits. All they have said is THAT Korean character is number 8,000-something. 
<br><br>
**There are a few problems with Unicode and English characters:**
1. **Incredibly wasteful:** 26-27 zeros and then a few ones for some characters (English characters fall down here). This results in text files taking up four times the space on disks.
2. **Some old computers can't interpret anything past 8 zeros:** They think the string ends. 
3. **Not backwards-compatible:** You have to be able to take this Unicode text and chuck it into something that only understands basic ASCII, and have it more or less work for English text. 