A cryptographic hash is a mathematical algorithm that maps data of any size to a fixed-length string, functioning as a unique "digital fingerprint". It is one-way (irreversible), deterministic (same input produces same output), and collision-resistant (nearly impossible for two inputs to yield the same hash). Hashes are used for file integrity by comparing the checksum of a downloaded file against a trusted source.

### **Core Properties of Cryptographic Hashes**
* **One-way (Preimage Resistance):** A hash function is computationally infeasible to reverse. Given a hash string, you cannot reconstruct the original data.
* **Deterministic:** A hash function always produces the exact same output (hash value) every time it is given the same input, regardless of when or where it is calculated.
* **Collision-Resistant:** It is practically impossible to find two distinct inputs that produce the same hash value.
* **Avalanche Effect:** A tiny modification (e.g., changing a single bit or newline) in the input produces a drastically different, unpredictable output hash.
<br><br>
### **Verifying File Integrity Using Hashes**
* **Generation:** A file creator generates a hash (a "checksum," such as SHA-256) of a file.
* **Transmission:** The creator shares the file and publishes the hash.
* **Verification:** The receiver downloads the file, calculates the hash of that download, and compares it with the published hash.
* **Result:** If the hashes match, the file is identical to the original. If they differ, the file was corrupted or altered.
<br><br>
### **Why the Same Content Can Hash Differently**

Even if the content appears identical, hashes can differ due to metadata or formatting changes that alter the underlying data.
* **Line Endings (CRLFs):** Files saved on Windows (CRLF) vs. Linux/macOS (LF) often hold different, hidden, line-ending characters.
* **File Metadata:** Changes to file creation dates, modification dates, or permissions can change the file's data.
* **File Formats:** Embedding the same text inside a .txt file versus a .docx file results in different binary data, and therefore, different hashes.
* **Collision Attacks**: A cryptographic exploit that finds two distinct inputs producing the same hash value (a "hash collision"). By generating a legitimate file and a malicious file with identical signatures, attackers can bypass digital signatures and data integrity checks, substituting trusted content for malicious content without detection.