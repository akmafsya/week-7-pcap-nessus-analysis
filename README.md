# Week 6 & Week 7 Lab Answers

## Q1. Analyse `packet1.pcap` and Find the Flag

### Evidence Screenshot

![Q1 PCAP 1 Base64 Evidence](screenshots/q1-pcap1-base64.png)

### Method

The packet capture was opened in Wireshark. Most packets were normal ICMP ping packets, but one ICMP packet looked different because it had a shorter frame length.

Useful filter:

```wireshark
icmp && frame.len == 70
```

The suspicious packet contained this Base64 payload:

```text
U1VDVEYyMDIze2FpX2lzX2Nvb2x9
```

After decoding the Base64 value, the result was:

```text
SUCTF2023{ai_is_cool}
```

### Answer

```text
SUCTF2023{ai_is_cool}
```

---

## Q2. Analyse `packet2.pcap` and Find the Flag

### Evidence Screenshots

![Q2 FTP URL Evidence](screenshots/q2-ftp-url.png)

![Q2 Club Tux Symbols](screenshots/q2-club-tux.png)

### Method

The second packet capture contained normal ICMP traffic, TCP traffic, and FTP traffic.

A suspicious TCP stream contained:

```text
Hello
How are you?
Are you a robot?
```

This looked like a clue, not the final flag.

After checking the FTP traffic, the FTP session showed a file being downloaded:

```text
global_thermonuclear_war.gamerules.txt
```

The FTP data stream contained this URL:

```text
https://tinyurl.com/yr5zprz4
```

The link led to a Google Doc called:

```text
Club Tux
```

The document contained strange symbols. The clue about robots and the decoded symbols pointed to:

```text
EX MACHINA AVA
```

### Answer

```text
SUCTF2023{EX_MACHINA_AVA}
```

If the platform requires lowercase:

```text
SUCTF2023{ex_machina_ava}
```

---

## Q3. Interpret an Nmap Output

### Evidence Screenshot

![Q3 Nmap Scan Evidence](screenshots/q3-nmap-scan.png)

The given Nmap output in the task sheet shows the following open ports and services:

```text
PORT      STATE  SERVICE        VERSION
21/tcp    open   ftp            vsftpd 2.3.4
22/tcp    open   ssh            OpenSSH 5.3p1
80/tcp    open   http           Apache 2.2.8
139/tcp   open   netbios-ssn
445/tcp   open   microsoft-ds   Windows 7 Professional 7601 Service Pack 1
```

### 1. What can an attacker do with each port?

| Port | Service | What an attacker can do |
|---|---|---|
| `21/tcp` | FTP / `vsftpd 2.3.4` | Try anonymous login, brute-force FTP credentials, download exposed files, upload files if permissions are weak, or exploit the known vulnerable vsftpd version. |
| `22/tcp` | SSH / `OpenSSH 5.3p1` | Attempt password guessing, brute-force attacks, or use stolen credentials to gain remote shell access. |
| `80/tcp` | HTTP / `Apache 2.2.8` | Browse the website, enumerate directories, find exposed files, test web vulnerabilities, and look for outdated Apache issues or web app misconfigurations. |
| `139/tcp` | NetBIOS-SSN | Enumerate Windows NetBIOS information such as computer names, workgroups, users, and shares. |
| `445/tcp` | Microsoft-DS / SMB | Enumerate SMB shares, attempt SMB login, access shared files, brute-force credentials, or exploit SMB vulnerabilities if the system is unpatched. |

### 2. What vulnerabilities are likely present based on the version?

| Service | Likely Vulnerability |
|---|---|
| `vsftpd 2.3.4` | This version is known for a backdoor vulnerability, commonly linked to CVE-2011-2523. If vulnerable, it can allow remote shell access. |
| `OpenSSH 5.3p1` | Very old SSH version. The main risks are weak passwords, brute force, outdated cryptographic settings, and poor configuration. |
| `Apache 2.2.8` | Outdated Apache version. It may contain old vulnerabilities, insecure modules, or web server misconfigurations. |
| `NetBIOS 139` | Information disclosure through enumeration of names, users, and shares. |
| `SMB 445 / Windows 7 SP1` | Windows 7 is outdated. If unpatched, it may be vulnerable to SMB attacks such as MS17-010 / EternalBlue. |

### 3. Which one is the highest risk and why?

The highest risk is:

```text
21/tcp - FTP - vsftpd 2.3.4
```

The reason is that `vsftpd 2.3.4` is a known vulnerable version with a backdoor vulnerability. If the target is vulnerable, an attacker may be able to gain remote shell access quickly.

Another very high-risk service is:

```text
445/tcp - SMB - Windows 7 Professional SP1
```

This is also dangerous because Windows 7 is outdated and SMB vulnerabilities such as MS17-010 can lead to remote code execution if the system is not patched.

### 4. What attack path can be built from this?

A possible attack path is:

1. Start with service enumeration using Nmap.
2. Identify the vulnerable FTP service running `vsftpd 2.3.4`.
3. Attempt to exploit the FTP backdoor vulnerability to gain initial shell access.
4. If FTP exploitation fails, enumerate SMB on ports `139` and `445`.
5. Look for open shares, weak credentials, or leaked files.
6. Try any discovered credentials on SSH port `22`.
7. Enumerate the web server on port `80` for exposed files, hidden directories, or web vulnerabilities.
8. After gaining access, perform privilege escalation and collect evidence.

### 5. What should be the remediation?

Recommended remediation:

```text
- Replace or upgrade vsftpd 2.3.4 immediately.
- Disable anonymous FTP login.
- Use SFTP instead of FTP where possible.
- Patch or replace Windows 7 because it is outdated.
- Disable SMBv1.
- Restrict SMB ports 139 and 445 using firewall rules.
- Update Apache to a supported version.
- Harden SSH by disabling password login where possible and using key-based authentication.
- Use strong passwords and account lockout protection.
- Expose only required services to the network.
- Run regular vulnerability scans and apply security patches.
```

---

## Q4. Identify the OS Using TTL

### Evidence Screenshots

![Q4 TTL Linux Evidence](screenshots/q4-ttl-linux.png)

![Q4 TTL Cisco Evidence](screenshots/q4-ttl-cisco.png)

![Q4 TTL Windows Evidence](screenshots/q4-ttl-windows.png)

TTL values can help estimate the operating system because different operating systems commonly start with different default TTL values.

| Image | TTL Value | Likely OS / Device |
|---|---:|---|
| Image 1 | `64` | Linux / Unix-like system |
| Image 2 | `255` | Cisco device / router / network device |
| Image 3 | `128` | Windows system |

### Explanation

- `TTL 64` usually indicates Linux or a Unix-like system.
- `TTL 128` usually indicates Windows.
- `TTL 255` usually indicates Cisco IOS, routers, switches, or network appliances.
- TTL fingerprinting is only an estimate because TTL decreases by 1 for every router hop.

---

## Q5. Analyse the Nessus File: Ghostcat

### Evidence Screenshot

![Q5 Nessus Ghostcat Evidence](screenshots/q5-nessus-ghostcat.png)

The Nessus result shows a critical vulnerability named:

```text
Apache Tomcat AJP Connector Request Injection (Ghostcat)
```

This finding affects Apache Tomcat's AJP connector.

### 1. What is the affected port number?

```text
8009/tcp
```

### 2. What is the affected protocol?

```text
AJP / ajp13
```

AJP means Apache JServ Protocol.

### 3. What is the CVSS score of the vulnerability found?

```text
CVSS v3.0 Base Score: 9.8 Critical
```

### 4. Can you find any exploit related to this vulnerability?

Yes. Nessus shows:

```text
Exploit Available: true
```

This means public exploit information exists for the vulnerability.

### 5. Find the CVE for this vulnerability.

The main Ghostcat CVE is:

```text
CVE-2020-1938
```

### Additional Nessus Details

```text
Nessus Plugin ID: 134862
Finding name: Apache Tomcat AJP Connector Request Injection (Ghostcat)
Affected host: 192.168.232.139
Affected port: 8009/tcp
Affected protocol: ajp13
Risk factor: Critical
CVSS v3.0 Base Score: 9.8
```

### Recommended Fix

Recommended remediation:

```text
- Update Apache Tomcat to a patched version.
- Disable AJP if it is not needed.
- Bind AJP to localhost only if possible.
- Require a secret/password for AJP.
- Block external access to TCP port 8009 using firewall rules.
```
