# Number Systems

## 1. Introduction

A number system is a way of writing and representing numbers.

We use numbers in everyday life to count things, calculate money, and measure distance.

Computers also use numbers, but they mainly work with a number system called **Binary**.

There are four important number systems in computing:

- Binary (Base 2)
- Decimal (Base 10)
- Octal (Base 8)
- Hexadecimal (Base 16)

## 2. Why It Matters

Number systems are important in computing and cybersecurity because:

- Computers understand data using 0 and 1.
- Binary helps us understand how computers store information.
- Hexadecimal is used in MAC addresses and memory addresses.
- Octal is used in Linux file permissions.
- Binary helps us understand IP addresses and subnetting.
- Security professionals use hexadecimal to examine files and network packets.

## 3. How It Works

Every number system has a base.

The base tells us how many different digits we can use.

For example:

**Decimal (Base 10)**

Uses 10 digits:

```text
0 1 2 3 4 5 6 7 8 9
```

**Binary (Base 2)**

Uses only 2 digits:

```text
0 1
```

**Octal (Base 8)**

Uses 8 digits:

```text
0 1 2 3 4 5 6 7
```

**Hexadecimal (Base 16)**

Uses 16 symbols:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

In hexadecimal, A means 10, B means 11, and F means 15.

## 4. Key Concepts

### Bit

A bit is the smallest unit of computer data.

It can only be:

```text
0 or 1
```

### Nibble

A group of 4 bits.

Example:

```text
1010
```

### Byte

A group of 8 bits.

Example:

```text
11001010
```

### Base

The number of different digits used in a number system.

### Binary

A number system that uses only 0 and 1.

### Hexadecimal

A number system that uses 0–9 and A–F.

## 5. Types and Categories

### 1. Binary (Base 2)

- Uses: 0 and 1.
- Mainly used by computers.

Example:

```text
1010 = 10 in decimal
```

### 2. Decimal (Base 10)

- Uses: 0 to 9.
- Used in everyday life.

Example:

```text
25, 100, 500
```

### 3. Octal (Base 8)

- Uses: 0 to 7.
- Commonly used in Linux permissions.

Example:

```bash
chmod 755 file.txt
```

### 4. Hexadecimal (Base 16)

- Uses: 0–9 and A–F.
- Used in networking and computer memory.

Example:

```text
FF = 255 in decimal
```

## 6. Practical Examples

### Example 1: Binary to Decimal

Convert 1010 into decimal.

Each position represents a power of 2.

```text
Binary:  1  0  1  0
Value:   8  4  2  1
         8 + 0 + 2 + 0

Answer = 10
```

Therefore:

```text
1010 (Binary) = 10 (Decimal)
```

### Example 2: Decimal to Binary

Convert 10 into binary.

Divide by 2 and write down the remainders:

```text
10 ÷ 2 = 5 remainder 0
5 ÷ 2  = 2 remainder 1
2 ÷ 2  = 1 remainder 0
1 ÷ 2  = 0 remainder 1
```

Read the remainders from bottom to top:

```text
10 (Decimal) = 1010 (Binary)
```

### Example 3: Hexadecimal to Decimal

Convert FF into decimal.

```text
F = 15

15 × 16 = 240
15 × 1  = 15

240 + 15 = 255
```

Answer:

```text
FF (Hexadecimal) = 255 (Decimal)
```

## 7. Commands and Tools

You can convert numbers using PowerShell and Linux.

### Windows PowerShell

Convert decimal to binary:

```powershell
[Convert]::ToString(10, 2)
```

Convert decimal to hexadecimal:

```powershell
[Convert]::ToString(255, 16)
```

Convert binary to decimal:

```powershell
[Convert]::ToInt32("1010", 2)
```

Convert hexadecimal to decimal:

```powershell
[Convert]::ToInt32("FF", 16)
```

### Linux

Convert decimal to binary:

```bash
echo "obase=2;10" | bc
```

Convert decimal to hexadecimal:

```bash
printf '%X\n' 255
```

### Useful Tools

- CyberChef: Convert and analyze different types of data.
- Python: Perform number conversions.
- HxD: View file data in hexadecimal.
- Wireshark: Inspect network packets.

## 8. Cybersecurity Relevance

Number systems are useful in cybersecurity.

### 1. IP Addresses

Computers use binary to understand IP addresses.

Example:

```text
192.168.1.1
```

Understanding binary helps with IP addressing and subnetting.

### 2. MAC Addresses

MAC addresses are usually written in hexadecimal.

Example:

```text
00:1A:2B:3C:4D:5E
```

### 3. Linux Permissions

Linux uses octal numbers to represent file permissions.

Example:

```bash
chmod 755 file.txt
```

### 4. File Analysis

Security professionals use hexadecimal to inspect files and identify their contents.

### 5. Network Packet Analysis

Tools like Wireshark display packet data in hexadecimal.

## 9. Hands-on Practice

### Exercise 1: Binary to Decimal

Convert these numbers into decimal:

```text
1010
1100
1111
10000
```

### Exercise 2: Decimal to Binary

Convert these numbers into binary:

```text
10
20
25
50
```

### Exercise 3: Hexadecimal to Decimal

Convert these numbers into decimal:

```text
A
F
1F
FF
```

### Exercise 4: Try PowerShell

Run these commands:

```powershell
[Convert]::ToString(25, 2)
[Convert]::ToString(100, 16)
[Convert]::ToInt32("FF", 16)
```

Observe the results.

### Exercise 5: Explore Linux Permissions

Run:

```bash
ls -l
chmod 755 file.txt
ls -l file.txt
```

Observe how file permissions change.

## 10. Key Takeaways

- A number system is a way of representing numbers.
- Binary uses 0 and 1.
- Decimal uses 0 to 9.
- Octal uses 0 to 7.
- Hexadecimal uses 0 to 9 and A to F.
- A bit contains one binary digit.
- A nibble contains 4 bits.
- A byte contains 8 bits.
- Binary and hexadecimal are important in cybersecurity.
- Octal is useful for understanding Linux permissions.

## 11. References

1. [Khan Academy – Computer Science](https://www.khanacademy.org/computing/computer-science)
2. [GeeksforGeeks – Number Systems](https://www.geeksforgeeks.org/digital-logic/number-system-and-base-conversions/)
3. [CyberChef](https://gchq.github.io/CyberChef/)
4. [Python Documentation](https://docs.python.org/3/library/functions.html)
5. [Linux chmod Manual](https://man7.org/linux/man-pages/man1/chmod.1.html)
6. [Wireshark Documentation](https://www.wireshark.org/docs/)