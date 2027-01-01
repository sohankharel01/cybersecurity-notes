# How Computers Work

## 1. Introduction

A computer is an electronic device that accepts data, processes it according to instructions, stores information, and produces useful results.

Computers work through the cooperation of hardware and software.

- **Hardware:** The physical components of a computer.
- **Software:** Programs and instructions that tell the hardware what to do.

A computer follows a basic process:

1. Receives input.
2. Processes data.
3. Produces output.
4. Stores information when required.

This process is supported by the CPU, memory, storage devices, operating system, and other hardware components.

## 2. Why It Matters

Understanding how computers work is important because it helps us understand the technology we use every day.

It matters because:

- It explains how hardware and software work together.
- It helps identify computer performance problems.
- It provides a foundation for understanding operating systems.
- It helps us understand how programs execute.
- It builds essential knowledge for networking and cybersecurity.

For cybersecurity learners, understanding computer operations helps explain how attackers exploit systems and how defenders protect them.

## 3. How It Works

A computer performs several operations to execute instructions and process information.

### Step 1: Input

The computer receives data and instructions from an input device or another source.

Examples:
- Keyboard
- Mouse
- Microphone
- Network connection

### Step 2: Processing

The CPU executes instructions and performs calculations and logical operations.

The CPU works with memory to access the data and instructions it needs.

### Step 3: Memory

RAM temporarily holds the data and instructions that the CPU is currently using.

This allows the computer to access information faster than retrieving everything from long-term storage.

### Step 4: Output

After processing, the computer presents the result.

Examples:
- Displaying information on a monitor.
- Playing audio through speakers.
- Printing a document.

### Step 5: Storage

Data and programs can be saved to storage devices such as SSDs and HDDs.

Unlike RAM, these devices retain stored information when the computer is turned off.

### Example: Opening a Web Browser

1. You click the browser icon.
2. The operating system loads the browser program from storage.
3. The program and required data are loaded into RAM.
4. The CPU executes the browser's instructions.
5. The browser appears on your screen.
6. When you visit a website, the browser communicates over a network to retrieve content.

## 4. Key Concepts

### Central Processing Unit (CPU)

The CPU is responsible for executing program instructions and performing calculations.

Its major components include:

- **Control Unit (CU):** Directs and coordinates CPU operations.
- **Arithmetic Logic Unit (ALU):** Performs arithmetic and logical operations.
- **Registers:** Small, fast storage locations inside the CPU.

### Memory (RAM)

RAM temporarily stores data and instructions currently being used by running programs.

It is volatile, meaning its contents are generally lost when power is removed.

### Storage

Storage devices keep data and programs for long-term use.

Examples:
- SSD
- HDD
- USB flash drive

### Motherboard

The motherboard is the main circuit board that connects computer components and allows them to communicate.

### Operating System

An operating system manages hardware resources and provides services for applications.

Examples:
- Windows
- Linux
- macOS

### BIOS and UEFI

BIOS and UEFI are firmware interfaces that help initialize hardware and start the operating system during the boot process.

UEFI is the modern successor to traditional BIOS.

### Booting

Booting is the process of starting a computer and loading its operating system.

## 5. Types and Categories

### Hardware

Physical components of a computer.

Common categories:

- Input devices
- Processing devices
- Output devices
- Storage devices
- Communication devices

### Software

Programs and instructions that run on a computer.

Main categories:

**System Software**
- Operating systems
- Device drivers
- Utility programs

**Application Software**
- Web browsers
- Text editors
- Media players
- Office applications

### Types of Computers

**Personal Computers**
- Desktop computers
- Laptops

**Servers**

Computers designed to provide services and resources to other devices.

**Mobile Computers**
- Smartphones
- Tablets

**Embedded Computers**

Computers built into other devices, such as cars, appliances, and industrial equipment.

## 6. Practical Examples

### Example 1: Running an Application

When you open a text editor:

1. The operating system receives your request.
2. The application is loaded from storage.
3. Its instructions and required data are placed in RAM.
4. The CPU executes the instructions.
5. The application appears on the screen.

### Example 2: Saving a File

When you save a document:

1. You select the Save option.
2. The application processes the save request.
3. The operating system handles the file operation.
4. The data is written to the selected storage device.
5. The file remains available after shutdown.

### Example 3: Connecting to the Internet

When you open a website:

1. You enter a website address.
2. The browser uses DNS to find the destination IP address.
3. The computer sends network requests.
4. The remote server responds.
5. The browser processes and displays the website.

## 7. Commands and Tools

Linux provides several commands for examining how a computer operates.

### 1. Check CPU Information

```bash
lscpu
```

Displays processor information such as architecture, cores, and CPU model.

### 2. Check Memory Usage

```bash
free -h
```

Displays RAM and swap memory usage.

### 3. Check Storage Devices

```bash
lsblk
```

Displays available storage devices and partitions.

### 4. Check Disk Space

```bash
df -h
```

Displays available and used filesystem space.

### 5. View Running Processes

```bash
ps aux
```

Displays running processes and their resource information.

### 6. Monitor System Activity

```bash
top
```

Provides a live view of processes and system resource usage.

### 7. Check Operating System Information

```bash
uname -a
```

Displays kernel and system information.

### 8. Check System Boot Time

```bash
uptime
```

Displays how long the system has been running and its load averages.

## 8. Cybersecurity Relevance

Understanding how computers work is essential for understanding cybersecurity threats and defensive techniques.

### 1. Process Security

Programs execute as processes on an operating system.

Security professionals examine processes to identify suspicious activity.

Examples:
- Unexpected processes
- Unauthorized program execution
- Suspicious resource usage

Useful command:

```bash
ps aux
```

### 2. Memory Security

Programs use RAM while executing.

Memory-related vulnerabilities can allow attackers to interfere with program execution or access sensitive information.

Examples:
- Buffer overflow
- Memory corruption
- Memory disclosure

### 3. Storage Security

Stored information can be targeted by attackers.

Examples:
- Data theft
- Ransomware
- Unauthorized file access

Security practices:
- Encrypt sensitive data.
- Maintain backups.
- Use proper file permissions.

### 4. Operating System Security

The operating system controls access to hardware, files, processes, and system resources.

Security practices:
- Install security updates.
- Use strong authentication.
- Apply least-privilege permissions.
- Disable unnecessary services.

### 5. Boot Security

Attackers may attempt to interfere with the boot process or compromise firmware.

Security practices:
- Enable Secure Boot where supported.
- Protect firmware settings.
- Keep firmware updated.

## 9. Hands-on Practice

Perform these activities on your Linux machine or virtual machine.

### Exercise 1: Explore CPU Information

```bash
lscpu
```

Identify:
- CPU model
- CPU architecture
- Number of cores
- Number of threads

### Exercise 2: Examine Memory

```bash
free -h
```

Identify:
- Total RAM
- Used RAM
- Available RAM
- Swap usage

### Exercise 3: Explore Storage

```bash
lsblk
df -h
```

Identify:
- Available storage devices
- Disk partitions
- Mounted filesystems
- Available disk space

### Exercise 4: Examine Running Processes

```bash
ps aux
```

Find:
- Process ID (PID)
- Process owner
- CPU usage
- Memory usage

### Exercise 5: Observe System Activity

```bash
top
```

Observe how CPU and memory usage change while programs are running.

### Exercise 6: Explore System Information

```bash
uname -a
uptime
```

Identify your operating system kernel and system uptime.

## 10. Key Takeaways

- Computers work through cooperation between hardware and software.
- The CPU executes instructions and processes data.
- RAM temporarily holds active data and instructions.
- Storage keeps information for long-term use.
- The operating system manages hardware and software resources.
- The boot process initializes the computer and loads the operating system.
- Understanding processes, memory, storage, and operating systems builds a foundation for cybersecurity.

## 11. References

- [How Computers Work - GCFGlobal](https://edu.gcfglobal.org/en/computerbasics/)
- [Computer Hardware - IBM](https://www.ibm.com/think/topics/computer-hardware)
- [Operating System Concepts - Operating System Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [UEFI Specifications](https://uefi.org/specifications)