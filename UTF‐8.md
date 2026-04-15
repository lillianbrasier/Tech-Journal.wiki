UTF-8 starts by taking ASCII and if you have something under 128, that can just be expresses as 7 digits, you put down a zero, and then you put the same numbers that you would otherwise. If you have something above 128, you put down a 1 which represents the start of a new character, and this character is going to be 2 bytes long (16 bits). And if on the next byte you start at "10," this would represent a continuation, and you fill in the other numbers in all the following bits. When you calculate it, you can take off those headers 
* 'A' = 01000001 (still 65)

<img width="1000" height="673" alt="Screenshot 2026-04-14 212706" src="https://github.com/user-attachments/assets/a298a954-1fa1-480c-965d-1ff3391c8837" />
