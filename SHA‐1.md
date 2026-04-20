SHA-1 (Secure Hash Algorithm 1) is a cryptographic hash function that takes input data and produces a 160-bit (20-byte) hash value, typically rendered as a 40-digit hexadecimal number.

### Key Aspects of SHA-1:
* **Purpose:** Primarily used to verify data integrity and authenticity. It creates a unique "fingerprint" of data, so any alteration to the original data will change the hash.
* **Weaknesses:** SHA-1 is vulnerable to collision attacks, where two different inputs produce the same hash output (e.g., the 2017 "SHAttered" attack). This makes it unsuitable for secure digital signatures or certificate validation.
* **Applications:** Historically used in SSL/TLS certificates, Git version control, and file verification (checksums).

