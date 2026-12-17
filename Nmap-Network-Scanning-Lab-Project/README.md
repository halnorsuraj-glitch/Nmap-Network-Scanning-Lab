# Nmap Network Scanning and Enumeration Lab

**Hands-on network scanning practical using Kali Linux and Metasploitable 2.**

This project documents my Nmap learning practicals with terminal screenshots. The lab covers host discovery, port scanning, service/version detection, operating-system detection, NSE script output and aggressive scanning.

> **Lab target shown in the screenshots:** `192.168.199.129`  
> Use this IP only if it is the address of your own isolated Metasploitable 2 lab machine. Your IP may be different.

---

## 1. Introduction

Nmap (Network Mapper) is a network exploration and security auditing tool. It helps identify hosts on a network, discover open ports, detect services and collect information about target systems.

## 2. Objectives

- Learn basic Nmap commands.
- Discover an active host in the lab network.
- Identify open ports and services.
- Practice service and version detection.
- Understand OS detection.
- Observe Nmap Scripting Engine (NSE) output.
- Understand the information collected by an aggressive scan.

## 3. Tools and Technologies Used

- Kali Linux
- Nmap
- Metasploitable 2
- VirtualBox / VMware (virtual lab environment)

## 4. Lab Setup and Target Identification

Kali Linux is the scanning machine and Metasploitable 2 is the intentionally vulnerable target. The target address visible in this practical evidence is `192.168.199.129`.

![Metasploitable 2 target information](01-metasploitable-ip.png)

## 5. Host Discovery Scan

Host discovery checks whether a target is reachable. The `-sn` option performs host discovery without a port scan.

**Command:**
```bash
nmap -sn 192.168.199.129
```

![Nmap host discovery command](02-nmap-host-discovery.png)

![Host discovery output](03-host-discovery-output.png)

## 6. Port Scanning

Port scanning checks target ports and reports their states, such as open, closed or filtered. The `-p-` option asks Nmap to scan all TCP ports.

**Command:**
```bash
nmap -p- 192.168.199.129
```

![All ports scan](04-all-ports-scan.png)

## 7. Service and Version Detection

The `-sV` option attempts to identify the services and version information running on discovered open ports.

**Command:**
```bash
nmap -sV 192.168.199.129
```

![Service and version detection](06-service-version-detection.png)

## 8. Operating System Detection

The `-O` option enables OS detection. Results depend on the target response and network conditions.

**Command:**
```bash
sudo nmap -O 192.168.199.129
```

![OS detection output](08-os-detection.png)

## 9. Vulnerability Scanning Using NSE

Nmap Scripting Engine (NSE) scripts extend Nmap's capabilities and can gather additional information or perform selected security checks. Review script behavior and use scripts only in an authorized lab.

**Example command (safe script category):**
```bash
nmap --script safe 192.168.199.129
```

The following screenshots show the NSE/script-scan terminal output captured during the practical. The exact scripts and findings should be interpreted from the terminal output; this README does not claim that every listed service is vulnerable.

![NSE scan output part 1](10-nse-scan-part-1.png)

![NSE scan output part 2](11-nse-scan-part-2.png)

![NSE scan output part 3](12-nse-scan-part-3.png)

![NSE scan output part 4](13-nse-scan-part-4.png)

![NSE scan output part 5](14-nse-scan-part-5.png)

![NSE scan output part 6](15-nse-scan-part-6.png)

## 10. Aggressive Scanning

The `-A` option enables several detection features, including OS detection, version detection, script scanning and traceroute. It can generate more traffic than a basic scan.

**Command:**
```bash
sudo nmap -A 192.168.199.129
```

![Aggressive scan output part 1](17-aggressive-scan-part-1.png)

![Aggressive scan output part 2](18-aggressive-scan-part-2.png)

![Aggressive scan output part 3](19-aggressive-scan-part-3.png)

![Aggressive scan output part 4](20-aggressive-scan-part-4.png)

## 11. Scan Summary and Analysis

The practical demonstrates a sequence of common Nmap activities:

| Practical | Nmap option / command | Purpose |
|---|---|---|
| Host discovery | `-sn` | Check whether a host is reachable |
| Port scan | `-p-` | Scan all TCP ports |
| Service detection | `-sV` | Identify services and versions |
| OS detection | `-O` | Estimate the target operating system |
| NSE scripts | `--script` | Run selected Nmap scripts |
| Aggressive scan | `-A` | Combine multiple information-gathering features |

Actual output depends on the lab target configuration and scan conditions. Refer to the screenshots for the evidence from this run.

## 12. Results and Findings

- The lab provided practice with host discovery and port scanning.
- Service/version detection displayed information about services found on the target.
- OS detection attempted to identify the target operating system.
- NSE output provided additional script-based information.
- Aggressive scanning combined several detection techniques in one scan.

## 13. Conclusion

This Nmap lab helped me practice basic network scanning and enumeration in a controlled virtual environment. It improved my understanding of host discovery, ports, services, OS detection, NSE scripts and aggressive scanning.

## 14. Disclaimer

This project is created for educational and ethical cybersecurity learning. Perform scans only on systems you own or have explicit permission to test. Metasploitable 2 is intentionally vulnerable and should be kept in an isolated lab network.

---

## Additional Command-Note Screenshots

The following screenshots are included as part of the original practical evidence. They show `-sn` host-discovery command notes; they are **not** proof of a vulnerability scan or an aggressive scan.

![Host discovery command note](05-host-discovery-command-note.png)

![Host discovery service note](07-host-discovery-service-note.png)

![Host discovery OS note](09-host-discovery-os-note.png)

![Host discovery vulnerability note](16-host-discovery-vulnerability-note.png)

![Host discovery aggressive note](21-host-discovery-aggressive-note.png)
