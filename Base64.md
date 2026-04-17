### Base64 Encoding

Base64 encoding is a popular encoding scheme used in HTTP by authentication headers. Base64 encodes data into characters from a set of 64: 

<img width="453" height="288" alt="image" src="https://github.com/user-attachments/assets/04f19cb1-c3b9-4437-b1c8-7aefba7a864e" />
<br><br>

Base64 encoding works by reading the input 6 bits at a time, converting that to a number from 0 - 63, then encoding that number as a character using a lookup table. For example, the number 0 encodes to an A, 26 to an a, 52 to a 0, etc. To properly encode, you take a given inputs position from the [ASCII table](https://github.com/lillianbrasier/Tech-Journal/wiki/ASCII) and convert it into binary. The last 6 bits are what gets encoded into Base64. Since bytes consist of 8 bits, but each Base64 character only needs 6 bits, padding is sometimes required to make up ant "missing bits".
* **Padding:** The practice of adding one or two = characters to the end of an encoded string to ensure the total length is a multiple of 4, filling in gaps when the input data is not divisible by 3 bytes.

<img width="698" height="191" alt="image" src="https://github.com/user-attachments/assets/02fd1ac3-3a08-432d-a42f-8d15bff3c8ef" />
<br><br>

### Base64 Decoding

To decode a Base64 encoded string we just reverse the process:

<img width="625" height="121" alt="image" src="https://github.com/user-attachments/assets/3ca95ed8-ad2c-4325-bcf3-bb7400798750" />
<br><br>

The Base64 encoded string SGK= decodes to Hi




