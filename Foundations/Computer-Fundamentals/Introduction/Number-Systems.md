# Number Systems

## 1. Introduction

A number system is a way of representing numbers using a specific set of symbols or digits.

Computers use number systems to represent, process, and store data. The most important number systems in computing are:

- Binary (Base 2)
- Decimal (Base 10)
- Octal (Base 8)
- Hexadecimal (Base 16)

Understanding number systems is important for learning computer fundamentals, networking, memory addressing, and cybersecurity.

## 2. Why It Matters

Number systems help us understand how computers represent information internally.

They are important because:

- Computers process data using binary.
- Memory addresses are commonly represented in hexadecimal.
- IP addresses and network masks can be understood through binary.
- Hexadecimal is commonly used to represent MAC addresses.
- Security professionals use hexadecimal when examining files, memory, and network data.

## 3. How It Works

Each number system uses a base (also called radix).

The base determines how many different digits are available.

For example:

**Decimal (Base 10)**

Uses digits from 0 to 9.

Example: `125`

**Binary (Base 2)**

Uses only 0 and 1.

Example: `1010`

**Octal (Base 8)**

Uses digits from 0 to 7.

Example: `17`

**Hexadecimal (Base 16)**

Uses digits from 0 to 9 and letters A to F.

Example: `1A`

In positional number systems, each digit represents a value based on its position and the base.

For example, binary `1010` means:

- 1 × 2³ = 8
- 0 × 2² = 0
- 1 × 2¹ = 2
- 0 × 2⁰ = 0

Total = 10 in decimal.

## 4. Key Concepts

### Base (Radix)

The number of unique digits used in a number system.

### Bit

A bit is the smallest unit of digital data. It can have a value of 0 or 1.

### Byte

A byte consists of 8 bits.

### Nibble

A nibble consists of 4 bits.

### Conversion

Changing a number from one number system to another.

Examples:

- Binary `1010` = Decimal `10`
- Decimal `10` = Binary `1010`
- Decimal `255` = Hexadecimal `FF`

## 5. Types and Categories

| Number System | Base | Digits Used |
|---|---:|---|
| Binary | 2 | 0, 1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

### Binary

Used internally by computers to represent data and instructions.

### Decimal

The standard number system used in everyday calculations.

### Octal

A compact way to represent groups of three binary bits. It is also used in Linux file permissions.

### Hexadecimal

A compact way to represent binary data. Each hexadecimal digit represents four binary bits.

## 6. Practical Examples

### Example 1: Binary to Decimal

Convert `1101` into decimal.

- 1 × 8 = 8
- 1 × 4 = 4
- 0 × 2 = 0
- 1 × 1 = 1

Answer: `13`

### Example 2: Decimal to Binary

Convert decimal `10` into binary.

Divide by 2 and record the remainders:

- 10 ÷ 2 = 5 remainder 0
- 5 ÷ 2 = 2 remainder 1
- 2 ÷ 2 = 1 remainder 0
- 1 ÷ 2 = 0 remainder 1

Read the remainders from bottom to top.

Answer: `1010`

### Example 3: Hexadecimal to Decimal

Convert hexadecimal `FF` into decimal.

- F = 15
- F = 15

(15 × 16) + (15 × 1) = 255

Answer: `255`

## 7. Commands and Tools

You can use Python and Linux commands to convert numbers between different bases.

### Python

```python
# Decimal to binary
print(bin(10))

# Decimal to hexadecimal
print(hex(255))

# Binary to decimal
print(int("1010", 2))

# Hexadecimal to decimal
print(int("FF", 16))

# Decimal to octal
print(oct(10))
```

### Linux Terminal

Convert decimal to hexadecimal:

```bash
printf '%X\n' 255
```

Convert decimal to binary:

```bash
echo "obase=2; 10" | bc
```

Convert binary to decimal:

```bash
echo $((2#1010))
```

## 8. Cybersecurity Relevance

Number systems are useful in many cybersecurity activities.

### Network Analysis

- IPv4 addresses can be represented in binary.
- Subnet masks use binary calculations.
- MAC addresses are commonly written in hexadecimal.

### File Analysis

Security professionals use hexadecimal editors to inspect file contents and identify file signatures.

### Memory Analysis

Memory addresses and raw memory contents are often displayed in hexadecimal.

### Linux Permissions

Linux permissions use octal notation.

For example:

```bash
chmod 755 file.sh
```

Here, `755` represents the file's permission settings.

### Packet Analysis

Tools such as Wireshark can display packet data in hexadecimal and ASCII formats.

## 9. Hands-on Practice

Try these exercises to improve your understanding.

### Exercise 1: Binary to Decimal

Convert the following binary numbers into decimal:

- `1010`
- `1100`
- `1111`
- `10000`

### Exercise 2: Decimal to Binary

Convert the following decimal numbers into binary:

- `5`
- `12`
- `25`
- `100`

### Exercise 3: Hexadecimal to Decimal

Convert:

- `A`
- `10`
- `1F`
- `FF`

### Exercise 4: Python Practice

Run the following commands in Python:

```python
print(bin(25))
print(hex(100))
print(int("11001", 2))
print(int("64", 16))
```

Observe the output and identify which number system is being used.

## 10. Key Takeaways

- A number system represents numbers using specific digits.
- Binary uses base 2 and is fundamental to computer operation.
- Decimal uses base 10 and is commonly used by humans.
- Octal uses base 8 and is useful for Linux permissions.
- Hexadecimal uses base 16 and is widely used in computing and cybersecurity.
- One byte contains 8 bits.
- Understanding number conversion helps with networking, file analysis, and security investigations.

## 11. References

- [Computer Science - Number Systems (GeeksforGeeks)](https://www.geeksforgeeks.org/digital-logic/number-system-in-digital-logic/)
- [Binary Number System - Wikipedia](https://en.wikipedia.org/wiki/Binary_number)
- [Python Built-in Functions](https://docs.python.org/3/library/functions.html)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html/)