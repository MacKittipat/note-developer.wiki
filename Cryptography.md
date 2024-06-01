### Encryption 
* Encryption is used when data needs to be protected so those without the decryption keys cannot access the original data.
* Example : 
  * AES-256
### Hash 
* One-way process where data is transformed into a fixed length alphanumeric string
* Commonly used to verify the integrity of data, commonly referred to as a checksum
* Example : 
  * SHA-256 (Secure Hash Algorithm 256-bit)
  * HMAC-SHA256 (Hash-Based Message Authentication Code with SHA-256)
    * Require key
### Digital Signature
### Encoding
* Commonly used when data cannot be transferred in its original format between systems or applications
* Reversible process and data can be encoded to a new format and decoded to its original format
* Encoding is not used to protect or secure data because it is easy to reverse
* Example :
  * Base64 Encoding : encoding binary data into ASCII text format 
  * URL Encoding : encodes special characters in a website’s URL


### Reference 
* https://www.packetlabs.net/posts/encryption-encoding-and-hashing/