# Chapter 7 – Presentation Layer (OSI Model)
## VITMEE Computer Networks – Study Notes

---

## 1. Introduction to Presentation Layer

The **Presentation Layer** is the sixth layer (Layer 6) of the OSI model.

**Definition:** The Presentation Layer is responsible for translating, formatting, encrypting, decrypting and compressing data so that different computer systems can understand and exchange information.

It acts as a **translator between computers**.

### Position in OSI Model

| Layer Number | Layer Name |
|---|---|
| 7 | Application Layer |
| **6** | **Presentation Layer** |
| 5 | Session Layer |
| 4 | Transport Layer |
| 3 | Network Layer |
| 2 | Data Link Layer |
| 1 | Physical Layer |

### Three Main Functions

1. Translation
2. Encryption and Decryption
3. Compression and Decompression

---

## 2. Translation (Data Format Conversion)

**Definition:** Translation is the process of converting data from one representation or format into another so that the receiving system can understand it.

Different computers and applications may use different data representations.

The Presentation Layer helps ensure that data is represented in a suitable format.

### Character Encoding

Character encoding is the process of representing characters using numerical values.

Example:

| Character | ASCII Decimal Value |
|---|---:|
| A | 65 |
| B | 66 |
| C | 67 |
| a | 97 |

### Important Encoding Standards

#### A. ASCII

ASCII stands for **American Standard Code for Information Interchange**.

- Standard ASCII uses 7 bits.
- Represents 128 characters.
- Used for English letters, numbers and symbols.
- Example: A = 65.

#### B. Unicode

- Supports characters from many languages.
- Can represent English, Tamil, Hindi, Chinese and many other languages.
- Commonly implemented using UTF-8, UTF-16 and UTF-32.

#### C. UTF-8

- A variable-length Unicode encoding.
- Uses 1 to 4 bytes per character.
- Widely used on the Internet.

### ASCII vs Unicode

| ASCII | Unicode |
|---|---|
| Standard ASCII uses 7 bits | Supports a very large range of characters |
| Represents 128 standard characters | Supports characters from many languages |
| Limited character set | International character support |

### Examples of Data Formats

| Data Type | Example Formats |
|---|---|
| Images | JPEG, PNG, GIF |
| Audio | MP3, WAV |
| Video | MP4, MPEG |
| Text | ASCII, Unicode |

**Important:** Translation means converting data from one representation or format into another.

---

## 3. Encryption and Decryption

Encryption and decryption are important functions used to protect information during communication.

### A. Encryption

**Definition:** Encryption is the process of converting readable data (plaintext) into an unreadable or protected form (ciphertext) using an encryption algorithm and a key.

### B. Decryption

**Definition:** Decryption is the reverse process of encryption. It converts ciphertext back into readable data using the appropriate decryption key.

### Important Terminology

| Term | Meaning |
|---|---|
| Plaintext | Original readable data |
| Ciphertext | Encrypted data |
| Encryption | Converts plaintext into ciphertext |
| Decryption | Converts ciphertext into plaintext |
| Key | Value used by a cryptographic algorithm |

### Example

Original message:

`HELLO`

After encryption:

`X7@P2`

After decryption:

`HELLO`

*The ciphertext is illustrative and does not represent a real encryption algorithm.*

### Types of Encryption

There are two major types of encryption.

#### A. Symmetric Key Encryption

In symmetric encryption, the same secret key is used for both encryption and decryption.

Example:

- Sender encrypts the message using Key A.
- Receiver decrypts the message using the same Key A.

**Examples:**
- AES (Advanced Encryption Standard)
- DES (Data Encryption Standard)

#### B. Asymmetric Key Encryption

Asymmetric encryption uses two different but mathematically related keys:

1. Public Key
2. Private Key

In public-key encryption:

- Sender encrypts data using the receiver's public key.
- Receiver decrypts it using their private key.

**Examples:**
- RSA
- ECC (Elliptic Curve Cryptography)

### Symmetric vs Asymmetric Encryption

| Symmetric Encryption | Asymmetric Encryption |
|---|---|
| Uses the same shared secret key | Uses public and private key pair |
| Generally faster | Generally slower |
| Secret key must be shared securely | Public key can be shared |
| Example: AES | Example: RSA |

### Important Exam Points

- Plaintext = Original readable data.
- Ciphertext = Encrypted data.
- Encryption = Plaintext → Ciphertext.
- Decryption = Ciphertext → Plaintext.
- AES = Symmetric encryption.
- DES = Symmetric encryption.
- RSA = Asymmetric encryption.
- ECC = Asymmetric encryption.

---

## 4. Compression and Decompression

### Compression

**Definition:** Compression is the process of reducing the size of data to save storage space and reduce the amount of data that needs to be transmitted.

### Decompression

**Definition:** Decompression is the process of restoring compressed data into its usable original representation.

### Why is Compression Needed?

1. Reduces file size.
2. Saves storage space.
3. Reduces transmission time in many situations.
4. Reduces network bandwidth requirements.

### Types of Compression

There are two major types:

#### A. Lossless Compression

**Definition:** Lossless compression is a compression technique in which the original data can be reconstructed exactly after decompression.

- No information is lost.
- Original data can be recovered exactly.
- Useful when every bit of information is important.

**Examples:**
- ZIP
- PNG
- GIF
- FLAC

Example:

Original data:

`AAAAABBBBCC`

Compressed representation (illustrative):

`5A 4B 2C`

After decompression:

`AAAAABBBBCC`

The original data is recovered exactly.

#### B. Lossy Compression

**Definition:** Lossy compression is a compression technique in which some information is permanently removed to reduce the file size.

- Some information is lost.
- Original data cannot be recovered exactly.
- Often produces smaller files than lossless compression.
- Commonly used for images, audio and video.

**Examples:**
- JPEG
- MP3
- Lossy MPEG video formats.

Example:

A photograph may lose some visual information during compression but can still look almost identical to the original.

### Lossless vs Lossy Compression

| Lossless Compression | Lossy Compression |
|---|---|
| No information is lost | Some information is lost |
| Exact original data can be recovered | Exact original data cannot be recovered |
| Usually produces larger compressed files | Often produces smaller compressed files |
| ZIP, PNG, FLAC | JPEG, MP3 |

### Important Examples to Remember

| Format | Compression Type |
|---|---|
| ZIP | Lossless |
| PNG | Lossless |
| GIF | Lossless |
| FLAC | Lossless |
| JPEG | Lossy |
| MP3 | Lossy |

### Compression vs Decompression

| Compression | Decompression |
|---|---|
| Reduces data size | Restores compressed data |
| Saves storage and bandwidth | Makes compressed data usable again |
| Usually performed before transmission | Usually performed after reception |

---

## 5. Other Important Concepts

### A. Data Representation

The Presentation Layer ensures that data is represented in a format understood by the receiving application.

Examples:
- Text encoding
- Image representation
- Audio representation
- Video representation

### B. Serialization

**Definition:** Serialization is the process of converting an object or structured data into a format that can be stored or transmitted.

Example:

A program contains a student object:

- Name: Ravi
- Age: 22

It can be converted into JSON:

```json
{
  "name": "Ravi",
  "age": 22
}
```

The JSON representation can then be transmitted or stored.

**Deserialization:** The reverse process of converting serialized data back into an object or structured representation.

Note: Serialization is a general computing concept, not an exclusive function of the OSI Presentation Layer.

### C. MIME

MIME stands for **Multipurpose Internet Mail Extensions**.

It extends email formats to support different types of content.

MIME supports:
- Images
- Audio
- Video
- Email attachments
- Different character sets

Example:

An email can contain a PDF attachment because of MIME-related formatting conventions.

Note: MIME is commonly associated with Internet application protocols rather than being a dedicated OSI Presentation Layer protocol.

### D. Important Protocols and Formats

| Name | Purpose |
|---|---|
| ASCII | Character encoding |
| Unicode | International character representation |
| JPEG | Image format |
| PNG | Image format |
| MPEG | Audio/video coding standards |
| SSL/TLS | Cryptographic protection of communication |

**Important clarification:** In the theoretical OSI model, encryption, compression and translation are Presentation Layer functions. In real-world TCP/IP networks, these functions may be implemented at different places.

TLS, for example, is commonly implemented above TCP rather than as a separate OSI Presentation Layer protocol.

---

## 6. Working of the Presentation Layer

Consider a situation where you send a photograph to your friend.

The process:

1. The Application Layer prepares the data for network communication.
2. The Presentation Layer handles data representation.
3. It may compress the photograph.
4. It may encrypt the data.
5. The data is passed to the Session Layer.
6. At the receiving end, the corresponding operations are reversed when necessary.

**Important:** Not every message must undergo all three operations. The operations depend on the application and communication requirements.

---

## 7. Important Differences – Quick Revision

| Concept 1 | Concept 2 |
|---|---|
| Encryption: Readable to protected form | Decryption: Protected to readable form |
| Compression: Reduces data size | Decompression: Restores compressed data |
| Lossless: Exact recovery | Lossy: Some information lost |
| Symmetric: Same secret key | Asymmetric: Public/private key pair |
| ASCII: Standard 7-bit encoding | Unicode: International character standard |

---

## 8. Important VITMEE Questions and Answers

| Question | Answer |
|---|---|
| Which layer is the Presentation Layer? | Layer 6 |
| What is its main purpose? | Data representation |
| What are its three main functions? | Translation, encryption and compression |
| What is plaintext? | Readable original data |
| What is ciphertext? | Encrypted data |
| What converts ciphertext to plaintext? | Decryption |
| Which encryption uses the same secret key? | Symmetric encryption |
| Which encryption uses two related keys? | Asymmetric encryption |
| Give an example of symmetric encryption. | AES |
| Give an example of asymmetric encryption. | RSA |
| Give an example of lossless compression. | ZIP |
| Give an example of lossy compression. | JPEG |
| How many bits does standard ASCII use? | 7 bits |
| How many characters does standard ASCII represent? | 128 |
| What is the maximum number of bytes UTF-8 uses per character? | 4 bytes |
| Which layer handles data formatting in the OSI model? | Presentation Layer |

---

## 9. Important Points to Memorize for VITMEE

1. Presentation Layer is Layer 6 of the OSI model.
2. It acts as a translator between different computer systems.
3. Its three major functions are translation, encryption/decryption and compression/decompression.
4. Standard ASCII uses 7 bits and represents 128 characters.
5. Unicode supports characters from many languages.
6. UTF-8 uses 1 to 4 bytes per character.
7. Encryption converts plaintext into ciphertext.
8. Decryption converts ciphertext into plaintext.
9. Symmetric encryption uses the same secret key.
10. Asymmetric encryption uses a public and private key pair.
11. AES and DES are symmetric encryption algorithms.
12. RSA and ECC are asymmetric encryption algorithms.
13. Lossless compression allows exact recovery of original data.
14. Lossy compression permanently removes some information.
15. ZIP, PNG, GIF and FLAC are examples of lossless formats.
16. JPEG and MP3 are examples of lossy formats.
17. MIME stands for Multipurpose Internet Mail Extensions.
18. Serialization converts objects into a format suitable for storage or transmission.
19. Deserialization converts serialized data back into structured data.

---

## 10. Quick Revision – One-Minute Summary

| Topic | Remember |
|---|---|
| Presentation Layer | Layer 6 |
| Main purpose | Data representation |
| Translation | Data format conversion |
| Encryption | Plaintext → Ciphertext |
| Decryption | Ciphertext → Plaintext |
| Symmetric encryption | Same secret key |
| Asymmetric encryption | Public and private keys |
| AES | Symmetric |
| RSA | Asymmetric |
| Compression | Reduces data size |
| Decompression | Restores compressed data |
| Lossless | Exact recovery |
| Lossy | Information permanently lost |
| ASCII | 7 bits, 128 characters |
| Unicode | Supports many languages |
| UTF-8 | 1–4 bytes per character |
| MIME | Multipurpose Internet Mail Extensions |

---

**End of Chapter 7 – Presentation Layer**

**VITMEE Preparation Tip:** Give special attention to:
- Three main functions of the Presentation Layer.
- Symmetric vs Asymmetric Encryption.
- AES vs RSA.
- Lossless vs Lossy Compression.
- ASCII vs Unicode.
- Compression format examples.

These concepts are especially useful for concept-based multiple-choice questions.