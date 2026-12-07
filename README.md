<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/388314cd-6cff-453c-9e32-0270b844ae81" /># NMAP-UNI
A comprehensive practical guide to Nmap covering network scanning, host discovery, port scanning, service detection, OS detection, cybersecurity applications, troubleshooting, and best practices


# Nmap – Network Scanning & Enumeration Guide


## 1. Introduction to Nmap

Nmap (Network Mapper) is an open-source network scanning and security auditing tool. It is widely used by cybersecurity professionals, penetration testers, and network administrators to discover devices, identify open ports, detect services, and analyze network security.

Nmap helps users understand what devices are connected to a network and what services are running on those devices.

### Key Features
- Network discovery
- Port scanning
- Service and version detection
- Operating system detection
- Network mapping
- Firewall analysis
- NSE (Nmap Scripting Engine)

## 2. Installation and Configuration

### Installing Nmap on Kali Linux

Update the package repository:

```bash
sudo apt update
```

Install Nmap:

```bash
sudo apt install nmap -y
```

Verify installation:

```bash
nmap --version
```

### Installing on Ubuntu/Debian

```bash
sudo apt update
sudo apt install nmap -y
```

### Installing on Windows

1. Visit https://nmap.org/download.html
2. Download the Windows installer.
3. Run the installer.
4. Complete the installation.
5. Open Command Prompt and execute:

```cmd
nmap --version
```

## 3. Tool Functionality and Usage

### Basic Syntax

```bash
nmap [scan type] [options] [target]
```

Nmap supports different scanning techniques and options depending on the user's requirements.

![Uploading image.png…]()

### Important Nmap Commands

| Command | Function |
|---|---|
| `nmap TARGET` | Basic port scan |
| `nmap -sn TARGET` | Host discovery |
| `nmap -sV TARGET` | Service version detection |
| `sudo nmap -O TARGET` | OS detection |
| `sudo nmap -A TARGET` | Aggressive scan |
| `nmap -p 80 TARGET` | Scan a specific port |
| `nmap -p- TARGET` | Scan all TCP ports |
| `nmap -F TARGET` | Fast scan |
| `nmap -oN output.txt TARGET` | Save scan results |

## 4. Practical Demonstrations

All demonstrations should be performed on localhost or systems you own or have explicit permission to test.

### Task 1: Basic Port Scanning

Command:

```bash
nmap 127.0.0.1
```

Purpose:
- Identify commonly scanned TCP ports.
- Determine whether ports are open, closed, or filtered.

### Task 2: Host Discovery

Command:

```bash
nmap -sn 127.0.0.1
```

Purpose:
- Check whether a host responds to discovery probes.
- Discover active devices in an authorized network.

### Task 3: Service Version Detection

Command:

```bash
nmap -sV 127.0.0.1
```

Purpose:
- Identify services running on open ports.
- Attempt to determine service versions.

### Task 4: Operating System Detection

Command:

```bash
sudo nmap -O 127.0.0.1
```

Purpose:
- Attempt to identify the operating system.
- Analyze network responses.

### Task 5: Aggressive Scanning

Command:

```bash
sudo nmap -A 127.0.0.1
```

Purpose:
- Combine OS detection.
- Service version detection.
- Default script scanning.
- Traceroute.

### Task 6: Specific Port Scanning

Command:

```bash
nmap -p 80,443 127.0.0.1
```

Purpose:
- Scan specific ports.
- Check common HTTP and HTTPS ports.

### Task 7: Saving Scan Results

Command:

```bash
nmap -oN scan-results.txt 127.0.0.1
```

Purpose:
- Save scan results in a readable text file.
- Maintain records for documentation.

## 5. Nmap Scripting Engine (NSE)

Nmap includes a scripting engine that provides additional functionality for network discovery, service enumeration, and security auditing.

Example:

```bash
nmap -sC 127.0.0.1
```

This runs the default NSE script set against the target.

Another example:

```bash
nmap --script-help default
```

This displays information about the default script category.

Scripts should only be used against authorized systems.

## 6. Real-World Use Cases in Cybersecurity

### Network Security Auditing
Administrators use Nmap to identify devices and exposed services within their networks.

### Penetration Testing
Security professionals use Nmap during reconnaissance to identify open ports and running services.

### Asset Discovery
Organizations use Nmap to discover devices connected to their infrastructure.

### Vulnerability Assessment
Nmap scripts and service detection can assist in identifying potential security weaknesses that require further verification.

### Incident Response
Security teams can use network scanning to investigate unexpected services and exposed systems.

## 7. Common Issues

| Issue | Possible Cause |
|---|---|
| Command not found | Nmap is not installed |
| Permission denied | Insufficient privileges |
| Host seems down | Firewall or connectivity issue |
| All ports filtered | Firewall is blocking probes |
| OS detection unsuccessful | Insufficient response information |
| Scan takes too long | Large target or slow network |

## 8. Troubleshooting Steps

1. Verify installation using `nmap --version`.
2. Check network connectivity.
3. Confirm that the target address is correct.
4. Use elevated privileges when required.
5. Check firewall settings.
6. Review Nmap error messages.
7. Start with a basic scan before using advanced options.

## 9. Best Practices

- Always obtain permission before scanning.
- Scan only authorized networks and devices.
- Begin with basic scanning techniques.
- Understand scan results before making conclusions.
- Avoid unnecessarily aggressive scans.
- Keep Nmap updated.
- Document findings and observations.
- Do not publish confidential network information.

## 10. Learning Objectives

After completing this project, users should be able to:

- Understand the fundamentals of Nmap.
- Install and configure Nmap.
- Perform basic network discovery.
- Identify open and closed ports.
- Detect running services and versions.
- Understand OS detection.
- Use basic Nmap scripts.
- Interpret scan results.
- Apply Nmap in authorized cybersecurity assessments.

## 11. Conclusion

Nmap is an essential tool in network administration and cybersecurity. It provides powerful capabilities for network discovery, port scanning, service identification, and security auditing.

This repository serves as a practical learning resource for understanding Nmap and its applications in cybersecurity.

---

**Disclaimer:** This repository is intended strictly for educational and authorized security testing purposes. Never scan networks or devices without appropriate permission.

**Author:** Muhammad Anas & Syed Jameel Shah
