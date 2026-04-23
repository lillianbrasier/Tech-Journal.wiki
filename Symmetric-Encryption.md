Symmetric encryption is a cryptographic method that uses a single, shared secret key to both encrypt and decrypt data, ensuring confidentiality. It is highly efficient and fast, making it ideal for bulk data encryption, such as securing files, databases, and network traffic (e.g., AES, ChaCha20).
<br><br>
### Key Aspects of Symmetric Encryption
* **How it Works:** 
    * **key Generation & Sharing:** Both parties securely establish a shared secret key. 
    * **Encryption:** The sender uses the key and a symmetric algorithm to convert plaintext into ciphertext. 
    * **Transmission:** The ciphertext is sent over a network. Even if intercepted, it cannot be read without the key. 
    * **Decryption:** The recipient applies the same key to the ciphertext, converting it back to the original plaintext
* Main Types & Algorithms:
    * **Block Ciphers:** Encrypt data in blocks (e.g., AES-128, AES-256). An example would be encrypting a book by pages. 
    * **Stream Ciphers:** Encrypt data one bit or byte at a time (e.g., ChaCha20). An example would be encrypting a book by characters. 
    * **Common Algorithms:** AES (Advanced Encryption Standard), DES, 3DES, ChaCha20, and RC4.

