# Data Representation

## 1. Introduction

Data representation is the way computers store, process, and communicate information using binary digits (0 and 1).

Computers cannot directly understand human-readable text, images, audio, or videos. They represent these types of information using binary data.

Every piece of digital information is ultimately stored and processed as bits.

Examples of digital data include:

- Text and characters
- Numbers
- Images
- Audio
- Videos
- Files and programs

Understanding data representation is important for learning how computers work, how files are stored, and how digital information is analyzed in cybersecurity.

## 2. Why It Matters

Data representation helps us understand how information is stored and processed inside computers.

It matters because:

- Computers use binary to represent information.
- It explains how text, images, audio, and video are stored.
- It helps us understand file sizes and storage requirements.
- It provides a foundation for networking and data transmission.
- It helps cybersecurity professionals examine files and digital evidence.
- It helps identify unusual or manipulated data.

## 3. How It Works

Computers represent information using combinations of binary digits.

A binary digit is called a bit, and it can have one of two values: 0 or 1.

### Step 1: Representing Numbers

Computers represent numbers using binary.

For example:

```text
Decimal: 10
Binary:  1010
```

### Step 2: Representing Text

Characters are assigned numerical codes that computers can store in binary.

For example:

- The character `A` has ASCII value 65.
- Decimal 65 in binary is `01000001`.

Therefore, the letter `A` can be represented as:

```text
01000001
```

### Step 3: Representing Images

Digital images are made up of small elements called pixels.

Each pixel contains information about its color.

For example, in an RGB image, colors are represented using three components:

- Red
- Green
- Blue

Each component commonly uses 8 bits.

### Step 4: Representing Audio

Digital audio is created by converting sound waves into numerical samples.

Two important concepts are:

- **Sampling Rate:** Number of audio samples recorded per second.
- **Bit Depth:** Number of bits used to represent each sample.

### Step 5: Representing Video

Digital video consists of a sequence of images called frames, usually combined with audio.

Video files use encoding and compression to reduce storage requirements.

## 4. Key Concepts

### Bit

A bit is the smallest unit of digital information.

It can contain either 0 or 1.

### Byte

A byte consists of 8 bits.

Example:

```text
01000001
```

### Nibble

A nibble consists of 4 bits.

### ASCII

ASCII is a character encoding standard that represents English letters, numbers, and symbols using numerical values.

Example:

```text
A = 65
```

### Unicode

Unicode is a universal character standard designed to represent characters from many languages and writing systems.

UTF-8 is a widely used Unicode encoding.

### Pixel

A pixel is the smallest addressable element of a digital image.

### Resolution

Resolution describes the number of pixels in an image or display.

Example:

```text
1920 × 1080
```

### Compression

Compression reduces the amount of storage space or data required to represent information.

Two main types:

- Lossless Compression
- Lossy Compression

### Encoding

Encoding converts information into a particular format or representation.

Examples:
- UTF-8
- ASCII
- Base64

## 5. Types and Categories

Computers represent different types of data in different ways.

### 1. Numeric Data

Numbers are represented using binary.

Examples:
- Integers
- Floating-point numbers
- Positive and negative numbers

### 2. Text Data

Text is represented using character encoding standards.

Examples:
- ASCII
- UTF-8
- UTF-16

### 3. Image Data

Images are represented using pixels and color information.

Common image formats:

- JPEG
- PNG
- GIF
- WebP

### 4. Audio Data

Audio is represented through digital sound samples.

Common audio formats:

- MP3
- WAV
- AAC
- FLAC

### 5. Video Data

Video contains image frames and often audio.

Common video formats:

- MP4
- AVI
- MKV
- WebM

### 6. Binary and Executable Data

Programs and other files are stored as binary data.

Examples:

- EXE
- ELF
- DLL
- Shared libraries

## 6. Practical Examples

### Example 1: Representing a Character

The letter `A` has an ASCII decimal value of 65.

Its binary representation is:

```text
01000001
```

### Example 2: Representing a Number

Decimal 25 in binary:

```text
11001
```

### Example 3: Representing a File

A text file containing:

```text
Hello
```

is stored as encoded character data.

When saved using ASCII or UTF-8, its characters are represented by bytes.

### Example 4: Representing an Image

A 1920 × 1080 image contains:

```text
1920 × 1080 = 2,073,600 pixels
```

If it uses uncompressed 24-bit RGB color, its raw pixel data requires:

```text
2,073,600 × 3 = 6,220,800 bytes
```

This does not include file headers or other metadata.

Actual image files may be much smaller because of compression.

### Example 5: Understanding Base64

Base64 converts binary data into a text-based representation.

For example:

```text
Original text: Hello
Base64:        SGVsbG8=
```

Base64 is an encoding method, not encryption.

## 7. Commands and Tools

You can use Linux commands and Python to examine how data is represented.

### 1. View File Information

```bash
file filename.txt
```

Identifies the type of a file based on its contents and other information.

### 2. View File Contents in Hexadecimal

```bash
xxd filename.txt
```

Displays file contents in hexadecimal and ASCII.

### 3. Display Binary Data

```bash
xxd -b filename.txt
```

Displays file contents in binary format.

### 4. Check File Size

```bash
ls -lh filename.txt
```

Displays the file size in a human-readable format.

### 5. Calculate File Hash

```bash
sha256sum filename.txt
```

Calculates the SHA-256 hash of a file.

### 6. Python Character Representation

```python
character = "A"

print(ord(character))
print(format(ord(character), "08b"))
```

Output:

```text
65
01000001
```

### 7. Python Base64 Encoding

```python
import base64

text = "Hello"

encoded = base64.b64encode(text.encode())

print(encoded.decode())
```

Output:

```text
SGVsbG8=
```

### 8. Python Base64 Decoding

```python
import base64

encoded = "SGVsbG8="

decoded = base64.b64decode(encoded)

print(decoded.decode())
```

Output:

```text
Hello
```

## 8. Cybersecurity Relevance

Understanding data representation is important in cybersecurity because security professionals regularly examine digital information in different formats.

### 1. File Analysis

Security professionals inspect file contents to understand what a file contains.

Tools:
- `file`
- `xxd`
- Hex editors

### 2. Malware Analysis

Malware analysts examine binary files to understand their structure and identify suspicious content.

Understanding hexadecimal and binary representations helps during static analysis.

### 3. Digital Forensics

Digital forensic investigators examine files, storage devices, and digital evidence.

They may inspect:
- File headers
- Metadata
- Binary contents
- File signatures

### 4. Network Analysis

Network packets contain binary data.

Tools such as Wireshark allow analysts to inspect packet contents in hexadecimal and ASCII formats.

### 5. Encoding and Obfuscation

Attackers may use encoding to hide or transform information.

Examples:
- Base64
- Hexadecimal encoding
- URL encoding

Security professionals should understand that encoding is not the same as encryption.

### 6. File Integrity

Cryptographic hashes help verify whether file contents have changed.

For example:

```bash
sha256sum filename.txt
```

A changed file will generally produce a different SHA-256 hash.

## 9. Hands-on Practice

Perform these exercises on your Linux machine.

### Exercise 1: Create a Text File

```bash
echo "Hello Cybersecurity" > practice.txt
```

Check the file:

```bash
cat practice.txt
```

### Exercise 2: Examine File Representation

```bash
file practice.txt
xxd practice.txt
xxd -b practice.txt
```

Observe how readable text is represented as bytes.

### Exercise 3: Explore File Size

```bash
ls -lh practice.txt
wc -c practice.txt
```

Compare the displayed file size with its byte count.

### Exercise 4: Calculate a File Hash

```bash
sha256sum practice.txt
```

Now modify the file:

```bash
echo "Learning Data Representation" >> practice.txt
```

Calculate the hash again.

Observe how the hash changes when the file contents change.

### Exercise 5: Python Conversion

Run this Python code:

```python
text = "Cybersecurity"

for character in text:
    value = ord(character)
    binary = format(value, "08b")

    print(character, value, binary)
```

Observe how each character is represented numerically and in binary.

### Exercise 6: Base64 Practice

Run:

```python
import base64

message = "Cybersecurity"

encoded = base64.b64encode(message.encode())
decoded = base64.b64decode(encoded).decode()

print("Original:", message)
print("Encoded:", encoded.decode())
print("Decoded:", decoded)
```

Understand how encoding and decoding work.

## 10. Key Takeaways

- Computers represent information using binary digits.
- A bit is the smallest unit of digital information.
- A byte consists of 8 bits.
- Text is represented using character encoding standards such as ASCII and Unicode.
- Images use pixels and color information.
- Audio and video use digital representations of sound and moving images.
- Compression reduces the amount of data needed for storage or transmission.
- Encoding changes data representation but does not necessarily protect confidentiality.
- Binary and hexadecimal knowledge is useful in malware analysis, networking, and digital forensics.

## 11. References

- [Unicode Standard](https://www.unicode.org/standard/standard.html)
- [UTF-8 - Unicode FAQ](https://www.unicode.org/faq/utf_bom.html)
- [ASCII - RFC 20](https://www.rfc-editor.org/rfc/rfc20)
- [Base64 - RFC 4648](https://www.rfc-editor.org/rfc/rfc4648)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Python Documentation](https://docs.python.org/3/)