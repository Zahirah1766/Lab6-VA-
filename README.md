# Lab 6: Scanning

**Name:** Zahirah
**Class:** IKB21004 / IKB21403 — Vulnerability Analysis
**Week:** 7
**Submission Due:** 4/12/2026

---

## Table of Contents
- [Lab A: Nmap](#lab-a-nmap)
- [Lab B: Metasploit – Port Scanning](#lab-b-metasploit--port-scanning)
- [Lab C: File Analysis](#lab-c-file-analysis)
- [Overall Findings & Interpretation](#overall-findings--interpretation)

---

## Lab A: Nmap

### Setup

```bash
sudo apt update
mkdir lab && cd lab
mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

### Step 1 — Basic scan

```bash
nmap -p 8000 localhost
```

**Output:**
```
<paste your terminal output here>
```

**Answer:** Port 8000/tcp was reported `open`, confirming the Python HTTP server was reachable locally.

### Step 2 — Comparing scan features

```bash
nmap -sV -p 8000 localhost
nmap -v -p 8000 localhost
nmap -sT -p 8000 localhost
```

**Outputs:**
```
<paste each output here>
```

**Answer — differences observed:**
| Flag | What it adds |
|---|---|
| `-sV` | Identifies the exact service/version banner (e.g. `SimpleHTTP/0.6 Python/3.x`), not just open/closed state |
| `-v` | Adds verbose progress/timing detail to the scan process; the port result itself is unchanged |
| `-sT` | Performs a full TCP connect (completes the 3-way handshake) instead of a half-open SYN scan; same open/closed result but more "noisy" and logged on the target |

### Step 3 — Scanning another target

Target used: `scanme.nmap.org` *(replace with whatever site you were authorised to scan)*

```bash
nmap --top-ports 100 scanme.nmap.org
nmap -p 1-1000 scanme.nmap.org
```

**Outputs:**
```
<paste outputs here>
```

**Additional features tested from `nmap --help`:**
```bash
<e.g. nmap -O scanme.nmap.org>
<e.g. nmap -sS scanme.nmap.org>
```

**Observation:** `<note what each extra flag revealed, e.g. OS guess, scan speed/stealth difference>`

---

## Lab B: Metasploit – Port Scanning

```bash
msfconsole
search portscan
use auxiliary/scanner/portscan/syn
show options
set RHOSTS <target IP, same as Lab A>
set PORTS <same port range as Lab A>
set THREADS 20
run
```

**Output:**
```
<paste msfconsole scan output here>
```

**Answer — comparison to Nmap:**
The Metasploit SYN port scanner and `nmap -sS` both send a SYN packet and read the SYN/ACK or RST reply without completing the handshake, so they should report the **same set of open ports**. `<Confirm: "Results matched" or note any discrepancies and why, e.g. rate limiting, timing, firewall state change>`

---

## Lab C: File Analysis

*(Network_Scan.nessus, packet1.pcap, packet2.pcap)*

### Question 1 — packet1.pcap

**Method:** Analysed packet1.pcap using Wireshark and filtered ICMP packets to inspect their data payloads. Identified an unusual hexadecimal string in one packet and decoded it using hexadecimal-to-ASCII conversion, followed by Base64 decoding.

**Flag found:** SUCTF2023{ai_is_cool}.

**Evidence:** ICMP packet 37 contained the hexadecimal string:
55315644564559794d44497a6532467058326c7a58324e7662327839
After decoding it from hexadecimal and Base64, the flag SUCTF2023{ai_is_cool} was revealed.

### Question 2 — packet2.pcap

**Method:** Analysed packet2.pcap using Wireshark and examined the TCP conversations. Identified an FTP file transfer containing a TinyURL link. Opened the link and examined the Google document to identify the hidden clue.

**Flag found:** SUCTF2023{EX MACHINA AVA}.

**Evidence:** The FTP control stream revealed the filename global_thermonuclear_war.gamerules.txt. Following TCP stream 2 revealed the TinyURL:
https://tinyurl.com/yr5zprz4
The linked Google document contained encoded text that decoded to EX MACHINA AVA, revealing the flag.

### Question 3 — Interpreting the Nmap output

```
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 2.3.4
22/tcp  open  ssh         OpenSSH 5.3p1
80/tcp  open  http        Apache 2.2.8
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds Windows 7 Professional 7601 Service Pack 1
```

1. **What can an attacker do with each port?**
   - **21 (FTP):** Banner grab, test anonymous login, brute force credentials, upload/download files, and exploit the known vsftpd backdoor.
   - **22 (SSH):** Brute force, user enumeration, credential reuse; with valid creds — full remote shell.
   - **80 (HTTP):** Enumerate the web app, exploit flaws (SQLi/XSS/upload), or DoS the server.
   - **139/445 (SMB/NetBIOS):** Null-session enumeration of users/shares, pass-the-hash, and remote code execution.

2. **Likely vulnerabilities by version**
   - vsftpd 2.3.4 → CVE-2011-2523 backdoor (root shell via `:)` in username)
   - OpenSSH 5.3p1 → outdated, user-enumeration/auth-bypass issues (CVE-2016-6210, CVE-2015-5600)
   - Apache 2.2.8 → end-of-life, Apache Killer DoS (CVE-2011-3192)
   - Windows 7 SP1 (SMB) → MS17-010 EternalBlue (CVE-2017-0144)

3. **Highest risk:** Port 445 — EternalBlue gives unauthenticated, wormable remote code execution as SYSTEM, with reliable public exploits.

4. **Attack path:** Nmap scan → confirm MS17-010 with `smb-vuln-ms17-010` script → exploit EternalBlue for SYSTEM shell → dump credentials → lateral movement via pass-the-hash → pivot to the vsftpd backdoor or SSH with captured creds → persistence/exfiltration.

5. **Remediation:** Patch MS17-010 / disable SMBv1 / retire Windows 7; upgrade vsftpd or move to SFTP; upgrade OpenSSH with key-based auth; upgrade Apache and hide banners; segment the network and add IDS/IPS monitoring.

### Question 4 — OS Fingerprinting (TTL)

| Image | TTL | Inferred OS | Reasoning |
|---|---|---|---|
| Image 1 | 64 | Linux/Unix | Default Linux TTL is 64; prompt also shows a Linux shell |
| Image 2 | 255 | Network device (Cisco) | TTL 255 is typical of Cisco IOS routers/switches |
| Image 3 | 128 | Windows | Default Windows TTL is 128 |

### Question 5 — Nessus: Ghostcat

1. **Affected port:** 8009 (default Tomcat AJP connector)
2. **Affected protocol:** AJP (Apache JServ Protocol / AJP13)
3. **CVSS Score:** 9.8 (Critical, CVSSv3) — v2 base score 7.5
4. **Exploit available?** Yes — public PoCs exist, e.g. the Metasploit module `auxiliary/admin/http/tomcat_ghostcat` and Exploit-DB 48143. Allows arbitrary file read, and RCE if file upload is possible.
5. **CVE:** CVE-2020-1938


---

## Overall Findings & Interpretation

## Overall Findings & Interpretation

Overall, Labs A, B and C demonstrated how different cybersecurity tools and techniques can be used to identify and investigate potential security risks. Lab A used Nmap scanning to identify open ports, including port 8000, while Lab B used Metasploit to perform further security testing. The results highlighted the importance of comparing findings from different tools, as some tools may produce different results depending on their scanning methods and configurations. Lab C involved analysing network traffic using Wireshark and TShark to uncover hidden information, demonstrating the importance of inspecting packet contents and suspicious communications. The main remediation priorities are to close unnecessary open ports, secure exposed services, update vulnerable software, and continuously monitor network traffic.
