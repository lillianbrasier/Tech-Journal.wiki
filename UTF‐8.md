UTF-8 starts by taking ASCII and if you have something under 128, that can just be expresses as 7 digits, you put down a zero, and then you put the same numbers that you would otherwise. For characters above 127, UTF-8 uses 2 to 4 bytes, where the first byte starts with 11 to indicate the length, and continuation bytes start with 10. UTF-8 is backwards-compatible, avoids waste (excessive 0's), and at no point will it ever send 8 zeros in a row. 
* 'A' = 01000001 (still 65)

<img width="1000" height="673" alt="Screenshot 2026-04-14 212706" src="https://github.com/user-attachments/assets/a298a954-1fa1-480c-965d-1ff3391c8837" />
