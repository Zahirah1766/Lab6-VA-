# Lab 6: Scanning

**Name:** Siti Zahirah Amirah
**Class:** IKB21004 / IKB21403 — Vulnerability Analysis (L01-B04)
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

**Methodology:** Environment setup → stand up a test target → scan it with increasing detail → test scan techniques against both a local and a public target → save results.

### 1. Environment Setup

The lab was carried out inside a Kali Linux VM (VirtualBox), which comes with Nmap pre-installed.

![Kali Linux desktop running in VirtualBox](./lab6-screenshots/a01-kali-desktop.png)

*Figure A1: Kali Linux VM running inside VirtualBox, used as the attacker machine for this lab.*

A routine package update was attempted first, but failed to resolve `http.kali.org` — this is expected in an isolated/offline lab VM and does not affect the scanning exercises below, since Nmap itself was already installed.

![sudo apt update failing to resolve the Kali mirror](./lab6-screenshots/a02-apt-update.png)

*Figure A2: `sudo apt update` fails to resolve `http.kali.org` due to no external network access — not a blocker for this lab.*

### 2. Standing Up a Test Target

To have a safe, local target to scan, a minimal web server was set up using Python's built-in HTTP server, serving a one-line HTML page on port 8000.

```bash
mkdir lab && cd lab
mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![Creating the lab directory, index.html, and starting the Python HTTP server on port 8000](./lab6-screenshots/a03-setup-http-server.png)

*Figure A3: The `http-server` directory is created, a simple `index.html` is written, and `python3 -m http.server 8000` starts serving it.*

The page was confirmed working by browsing to it directly:

![Browser showing the Welcome to the Nmap Lab page served on port 8000](./lab6-screenshots/a04-browser-confirms-page.png)

*Figure A4: `http://127.0.0.1:8000` successfully returns the page, with a `200` logged by the server in the terminal.*

**Result:** a controlled local target — `127.0.0.1:8000` — is now live and ready to be scanned.

### 3. Step 1 — Basic Port Scan

The simplest possible scan checks just the one known port, to confirm Nmap can see the service at all.

```bash
nmap -p 8000 localhost
```

![Basic Nmap scan of port 8000 on localhost, showing it open](./lab6-screenshots/a05-nmap-basic-scan.png)

*Figure A5: Port 8000 is reported `open`, service guessed generically as `http-alt`.*

**Answer:** Port 8000/tcp was reported `open`, confirming the Python HTTP server was reachable locally.

### 4. Step 2 — Comparing Scan Features (`-sV`, `-v`, `-sT`)

```bash
nmap -sV -p 8000 localhost
nmap -v -p 8000 localhost
nmap -sT -p 8000 localhost
```

![Nmap -sV scan identifying SimpleHTTPServer 0.6 on Python 3.14.7](./lab6-screenshots/a06-nmap-sV-version-scan.png)

*Figure A6: `-sV` correctly identifies the service as `SimpleHTTPServer 0.6 (Python 3.14.7)` — exactly matching the server started above.*

![Verbose Nmap scan showing the SYN stealth scan phase and packet counts](./lab6-screenshots/a07-nmap-verbose-scan.png)

*Figure A7: `-v` reveals the SYN Stealth Scan phase itself, and reports exactly 1 packet sent / 2 received.*

![TCP connect scan confirming port 8000 open](./lab6-screenshots/a08-nmap-sT-connect-scan.png)

*Figure A8: `-sT` confirms the same result (port 8000 open) using a full TCP connect-scan instead of a SYN scan.*

**Answer — differences observed:**

| Flag | What it adds |
|---|---|
| `-sV` | Identifies the exact service/version banner (`SimpleHTTPServer 0.6`, `Python 3.14.7`), not just open/closed state |
| `-v` | Adds verbose progress/timing detail to the scan process (shows the SYN Stealth Scan phase); the port result itself is unchanged |
| `-sT` | Performs a full TCP connect (completes the 3-way handshake) instead of a half-open SYN scan; same open/closed result but more "noisy" and logged on the target, and doesn't need raw-socket/root privileges |

### 5. Step 3 — Scanning Another Target

Target used: `scanme.nmap.org` — Nmap's own official public test target, provided specifically for learners to scan safely and legally.

```bash
nmap -p 1-100 scanme.nmap.org
nmap -p 1-1000 scanme.nmap.org
```

![Nmap scan of scanme.nmap.org showing SSH and HTTP open](./lab6-screenshots/a10-nmap-scanme-range.png)

*Figure A9: `scanme.nmap.org` resolves to `45.33.32.156` and shows two open ports: `22/tcp` (ssh) and `80/tcp` (http).*

![Nmap scan of scanme.nmap.org across ports 1-1000, showing timing stats mid-scan](./lab6-screenshots/a11-nmap-scanme-timing.png)

*Figure A10: Widening the range to 1–1000 against the same public host is noticeably slower — Nmap's live timing stats show the SYN Stealth Scan still in progress after over a minute, since this is a real network scan rather than a local loopback one.*

**Additional features tested from `nmap --help`:**

```bash
nmap --help
nmap -Pn -p 1-100 scanme.nmap.org
nmap -sV -p 8000 -oN labA-result.txt 127.0.0.1
```

![Nmap help output listing scan types, timing, and output options](./lab6-screenshots/a12-nmap-help.png)

*Figure A11: Nmap's built-in reference — target specification, host discovery flags (`-Pn`, `-sn`), scan techniques (`-sS`, `-sT`, `-sU`...), and version-detection options — was reviewed to pick additional flags to test.*

![Nmap scan with -Pn against scanme.nmap.org, skipping host discovery](./lab6-screenshots/a13-nmap-Pn-no-ping.png)

*Figure A12: `-Pn` skips the initial ping/host-discovery step entirely and scans the ports directly — useful against hosts that block ICMP, which would otherwise make Nmap report them as "down". Same result (SSH + HTTP open) in slightly more time.*

![Nmap scan output saved to labA-result.txt and displayed with cat](./lab6-screenshots/a14-nmap-output-file.png)

*Figure A13: `-oN labA-result.txt` saves the scan output to a file instead of only printing it, confirmed by `cat`-ing the file afterward.*

**Observation:** `--help` surfaces many scan types beyond the default; `-Pn` is the one most worth knowing, since a target that blocks ping would otherwise appear entirely offline to Nmap even if its ports are reachable. `-oN` is the simplest way to keep a durable record of a scan for later review.

---

## Lab B: Metasploit – Port Scanning

**Methodology:** Locate the module → configure it → run it (hit a network error) → diagnose and fix the network issue → re-run successfully → review module detail.

```bash
msfconsole
search portscan
```

![msfconsole search results for portscan modules](./lab6-screenshots/b01-msf-search-portscan.png)

*Figure B1: Search results list several port-scanning modules — FTP bounce, NAT-PMP, SAP router, Xmas, ACK, TCP connect, and the SYN scanner used here (`auxiliary/scanner/portscan/syn`).*

```bash
use auxiliary/scanner/portscan/syn
show options
```

![Using the SYN port scanner module and showing its options](./lab6-screenshots/b02-msf-use-syn-module.png)

*Figure B2: Key options include `RHOSTS` (target host(s), required but blank by default), `PORTS` (default `1-10000`), and `THREADS` (default `1`).*

```bash
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
show options
```

![Setting RHOSTS, PORTS and THREADS, then confirming with show options](./lab6-screenshots/b03-msf-set-options.png)

*Figure B3: Options now show `RHOSTS 127.0.0.1`, `PORTS 8000`, `THREADS 20` — the same target used in Lab A.*

```bash
run
```

![Module run failing with "unable to get IP: eth0: no IPv4 address assigned"](./lab6-screenshots/b04-msf-run-fails-no-ip.png)

*Figure B4: The run fails with a `Pcaprub` error — `eth0: no IPv4 address assigned`. The underlying packet-capture library needs a valid IPv4 address on the interface to send raw SYN packets.*

This was diagnosed by checking the interfaces directly — `eth0` was up but had no IPv4 address, while only loopback (`127.0.0.1`) had one — and by checking the NetworkManager logs, which showed a DHCP transaction had begun but never completed with a lease.

```bash
ip link
ip -br -4 addr
journalctl -u NetworkManager
```

![ip link and ip -br -4 addr confirming eth0 has no IPv4 address](./lab6-screenshots/b05-ip-link-troubleshoot.png)

*Figure B5: `eth0` has no IPv4 line in the `-4 addr` output — only `lo` is listed.*

![NetworkManager service logs showing a DHCP transaction that began but no lease was granted](./lab6-screenshots/b06-networkmanager-log.png)

*Figure B6: The log shows `dhcp4 (eth0): activation: beginning transaction` followed by `state changed no lease` — confirming this was a network/DHCP issue, not a Metasploit misconfiguration.*

After renewing the network connection, `eth0` obtained a working address (`10.0.2.15`) on the VirtualBox NAT network, so the module was reconfigured and re-run:

```bash
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

![Options updated with the new working RHOSTS of 10.0.2.15](./lab6-screenshots/b07-msf-set-rhosts-fixed.png)

*Figure B7: `RHOSTS` updated to `10.0.2.15`, matching the newly assigned interface address.*

![Module run completing successfully this time](./lab6-screenshots/b08-msf-run-succeeds.png)

*Figure B8: The scan now completes cleanly — "Scanned 1 of 1 hosts (100% complete)" with no Pcaprub error.*

Finally, `VERBOSE` was enabled and `info` was used to review the module's full documentation directly inside `msfconsole`:

```bash
set VERBOSE true
run
info
```

![Setting VERBOSE true, running again, then showing full module info](./lab6-screenshots/b09-msf-verbose-and-info.png)

*Figure B9: `info` confirms this is the "TCP SYN Port Scanner" module, by kris katterjohn, which "Enumerate[s] open TCP services using a raw SYN scan" — matching the behavior observed throughout this lab.*

**Answer — comparison to Nmap:**

The Metasploit SYN port scanner and `nmap -sS` both send a SYN packet and read the SYN/ACK or RST reply without completing the handshake, so they report the **same set of open ports** — confirmed here, since both Lab A and Lab B identified port 8000 as open on the same target. The one practical difference observed in this lab wasn't in the result, but in the dependency: Metasploit's `portscan/syn` module needed a fully working, DHCP-assigned IPv4 address on the scanning interface before it could send raw packets at all, whereas Nmap ran without issue throughout Lab A on the same VM.

---

## Lab C: File Analysis

*(`Network_Scan.nessus`, `packet1.pcap`, `packet2.pcap`)*

```bash
ls ~/Downloads
# Network_Scan.nessus  packet1.pcap  packet2.pcap
wireshark --version
# Wireshark 4.6.6
```

![Wireshark version check confirming the analysis environment](./lab6-screenshots/c02-wireshark-version.png)

*Figure C0: Wireshark 4.6.6 confirmed available before starting analysis of the provided capture files.*

### Question 1 — `packet1.pcap`

**Method:** Opened in Wireshark first and tried a direct display filter for the word "flag" — this returned no results, meaning the flag isn't sitting in plaintext anywhere in the capture.

```
frame contains "flag"
```

![Wireshark filter 'frame contains "flag"' returning no matching packets](./lab6-screenshots/c01-packet1-flag-filter-empty.png)

*Figure C1: No packets match a plaintext "flag" filter — the flag must be hidden/encoded rather than sent in the clear.*

Switching to `tshark` on the command line, the ICMP packets' data payloads were extracted directly:

```bash
tshark -r ~/Downloads/packet1.pcap -Y icmp -T fields -e frame.number -e ip.src -e ip.dst -e icmp.type -e data.data
```

![tshark extracting ICMP data fields from packet1.pcap](./lab6-screenshots/c03-packet1-tshark-icmp-extract.png)

*Figure C2: Most ICMP packets carry the standard, incrementing `ping` payload pattern (`101112...`). Isolating the one payload that differs from this pattern (using `sort | uniq -c`, the same technique used in Question 2 below) surfaces a single non-standard hex string — the hidden flag data.*

That isolated hex string decodes in two steps: first from hex to raw text (which turns out to be Base64), then from Base64 to the final flag.

```bash
echo "<extracted hex string>" | xxd -r -p
# U1VDVEYyMDIze2FpX2lzX2Nvb2x9

echo "U1VDVEYyMDIze2FpX2lzX2Nvb2x9" | base64 -d
# SUCTF2023{ai_is_cool}
```

![Decoding the extracted hex via xxd and base64 to reveal the flag](./lab6-screenshots/c04-packet1-flag-decode.png)

*Figure C3: `xxd -r -p` converts the hidden hex payload to a Base64 string, and `base64 -d` decodes that to the final flag.*

**Flag found:** `SUCTF2023{ai_is_cool}`
**Evidence:** hidden inside a single non-standard ICMP echo-request payload, among otherwise-identical standard ping payloads; extracted with `tshark`/`data.data`, then decoded hex → Base64 → plaintext.

### Question 2 — `packet2.pcap`

**Method:** The same direct keyword search was tried first and came up empty for an actual flag string — the only match was an FTP server prompt, not a flag.

```bash
strings ~/Downloads/packet2.pcap | grep -Ei 'flag|SUCTF|CTF|password|secret'
# ecb331 User name okay, need password ...
```

Checking the ICMP traffic in this capture the same way as Question 1 showed every payload was identical (668 occurrences of the same hex, confirmed with `sort | uniq -c`) — so, unlike `packet1.pcap`, **nothing is hidden in the ICMP traffic here**. The real lead was elsewhere: an FTP session.

![grep for flag keywords and ICMP uniq-count showing no hidden ICMP data in packet2.pcap](./lab6-screenshots/c06-packet2-icmp-uniq-grep.png)

*Figure C4: All 668 ICMP payloads are identical — no hidden data there. The keyword grep only turns up an unrelated FTP login prompt.*

Looking at the FTP control stream directly showed a file being downloaded over a passive-mode data connection: `global_thermonuclear_war.gamerules.txt`.

```bash
# FTP control stream (follow TCP stream)
RETR global_thermonuclear_war.gamerules.txt
150 Opening BINARY mode data connection for global_thermonuclear_war.gamerules.txt
https://tinyurl.com/yr5zprz4
226 Transfer complete.
```

![FTP session downloading global_thermonuclear_war.gamerules.txt, revealing a tinyurl link](./lab6-screenshots/c05-packet2-ftp-stream-download.png)

*Figure C5: The downloaded file's content is visible directly in the FTP data stream — a shortened URL, `https://tinyurl.com/yr5zprz4`.*

To confirm this wasn't a transcription error, the raw TCP stream carrying that file (the FTP *data* connection, not the control connection) was followed and decoded independently:

```bash
tshark -r ~/Downloads/packet2.pcap -q -z follow,tcp,raw,2
# 68747470733a2f2f74696e7975726c2e636f6d2f7972357032727a340a

echo "68747470733a2f2f74696e7975726c2e636f6d2f7972357032727a340a" | xxd -r -p
# https://tinyurl.com/yr5zprz4
```

![Following the raw TCP data stream and decoding the hex to confirm the tinyurl link](./lab6-screenshots/c07-packet2-tcp-stream-url-decode.png)

*Figure C6: The FTP data connection's raw bytes, decoded independently with `xxd -r -p`, confirm the exact same URL: `https://tinyurl.com/yr5zprz4`.*

Visiting that shortened URL redirects to a Google Doc titled **"Club Tux"**, whose body renders its text in a custom symbol/dingbat font rather than normal letters:

![The tinyurl destination: a Google Doc titled "Club Tux" rendered in a custom symbol font](./lab6-screenshots/c08-packet2-tinyurl-destination-doc.png)

*Figure C7: The document's visible text is a string of custom glyphs (boxes, X's, O's) — the real characters are still there underneath, just displayed with a non-standard font.*

**Flag found:** *not fully recovered from the screenshot alone.* The trail (FTP download → tinyurl → Google Doc "Club Tux") is fully confirmed, but the final text is rendered in a custom font, so the glyphs can't be read reliably from a static image.
**Evidence:** `packet2.pcap` → FTP `RETR` of `global_thermonuclear_war.gamerules.txt` → file contents = `https://tinyurl.com/yr5zprz4` → redirects to a Google Doc ("Club Tux") with custom-font text.
**To finish this:** open the Google Doc link directly, select all the text (Ctrl/Cmd+A) and copy it into a plain-text editor — Google Docs stores the real underlying characters regardless of which font displays them, so copying (rather than reading the rendered glyphs) should reveal the actual flag text.

### Question 3 — Interpreting the Nmap Output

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
| Image 1 | 64 | Linux/Unix | Default initial TTL for Linux is 64 |
| Image 2 | 255 | Network device (Cisco) | TTL 255 is typical of Cisco IOS routers/switches |
| Image 3 | 128 | Windows | Default initial TTL for Windows is 128 |

**Image 1:**

![Ping to localhost on Fedora Linux showing ttl=64](./lab6-screenshots/c09-q4-image1-ttl64.png)

**Answer:** `ttl=64` on a Fedora (Linux) host's own loopback ping — confirms the host OS is Linux, since 64 is Linux/Unix's default initial TTL.

**Image 2:**

![Wireshark capture of an ICMP Time-to-live-exceeded packet with TTL=255](./lab6-screenshots/c10-q4-image2-ttl255.png)

**Answer:** `ttl=255` appears on the *reply* packet — an ICMP "Time-to-live exceeded" message, which network devices (routers/switches) generate themselves when forwarding a packet whose TTL hit zero. Cisco IOS devices default to an initial TTL of 255, so this identifies the responding device as a Cisco router/switch, not an end-host OS. (The `ttl=1` visible on the original packet is a value set intentionally low by the sender — typically for traceroute-style diagnostics — not an OS fingerprint.)

**Image 3:**

![Ping replies from 192.168.122.239 showing ttl=128](./lab6-screenshots/c11-q4-image3-ttl128.png)

**Answer:** `ttl=128` — confirms the replying host (`192.168.122.239`) is running Windows, since 128 is Windows' default initial TTL.

### Question 5 — Nessus: Ghostcat

**Method:** Rather than opening the `.nessus` file (which is just XML) in a GUI, it was searched directly on the command line for the "Ghostcat" finding block.

```bash
grep -in -C 5 -E 'Ghostcat|CVE-2020-1938|AJP' ~/Downloads/Network_Scan.nessus | head -80
```

![grep locating the Ghostcat finding and related CVE patch-summary entries in the raw .nessus XML](./lab6-screenshots/c12-nessus-grep-ghostcat.png)

*Figure C8: The grep confirms the finding is reported under plugin ID `134862`, `pluginName="Apache Tomcat AJP Connector Request Injection (Ghostcat)"`, on `port="8009"` with `protocol="tcp"`, alongside patch-summary entries referencing `CVE-2020-1938`.*

The exact line range of the full `<ReportItem>` block was then located and extracted directly:

```bash
sed -n '5272,5366p' ~/Downloads/Network_Scan.nessus
```

![sed extracting the full Ghostcat ReportItem block from the .nessus file](./lab6-screenshots/c13-nessus-ajp-detection-and-sed-start.png)

![Full Ghostcat ReportItem showing CVEs, CVSS scores, description, and solution](./lab6-screenshots/c14-nessus-ghostcat-reportitem-full.png)

*Figure C9/C10: The full finding block, confirming every detail of the vulnerability as actually reported by this scan.*

Nessus's own `plugin_output` for this finding also shows the **exact exploitation request it sent** to confirm the vulnerability — an AJP packet requesting `/WEB-INF/web.xml` through a JSP servlet-include path-info trick — along with the beginning of the file contents it successfully read back:

```
Nessus was able to exploit the issue using the following request:
GET /asdf/xxxxx.jsp ... /WEB-INF/web.xml ...
```

![Nessus plugin_output showing the raw AJP exploitation request sent to confirm the vulnerability](./lab6-screenshots/c15-nessus-plugin-output-exploit-request.png)

![Truncated output showing the start of web.xml successfully read back, and locating the affected host](./lab6-screenshots/c16-nessus-plugin-output-and-affected-host.png)

*Figure C11/C12: Nessus confirms successful exploitation — the truncated output begins with `<?xml version="1.0" encoding="ISO-8859-1"?>`, the start of the real `web.xml` file read off the server. The affected host was located by searching backward from this `ReportItem`'s line number for the nearest `<ReportHost>` tag: `awk 'NR<=5272 && /<ReportHost name=/{host=$0; line=NR} END{print "Line:",line; print host}' ~/Downloads/Network_Scan.nessus` → `192.168.232.139`.*

**Answers (from this scan directly):**

1. **Affected port:** `8009/tcp` (`svc_name="ajp13"`)
2. **Affected protocol:** AJP (Apache JServ Protocol / AJP13)
3. **CVSS Score:** CVSSv3 base **9.8** (Critical), temporal 8.8 — CVSSv2 base 7.5, temporal 5.9
4. **Exploit available?** Yes — confirmed in-scan: `exploit_available=true`, `exploit_code_maturity=POC`, `exploitability_ease="Exploits are available"`, and `exploited_by_nessus=true` — Nessus didn't just flag this, it actively exploited it and read `/WEB-INF/web.xml` off the target as proof (shown above). The plugin used was `ajp_lfi_ghostcat.nbin` (plugin ID `134862`).
5. **CVE:** `CVE-2020-1938` (the Ghostcat LFI itself), with `CVE-2020-1745` also referenced in the same finding block (a related Tomcat/AJP RCE fixed in the same patch round)
6. **Affected host:** `192.168.232.139`

**Solution (as reported by the scan):** Update the AJP configuration to require authorization and/or upgrade the Tomcat server to 7.0.100, 8.5.51, 9.0.31 or later.

---

## Overall Findings & Interpretation

Across all three labs, the same target service (a simple HTTP server on port 8000) was identified consistently by both Nmap (Lab A) and Metasploit's SYN scanner (Lab B), confirming that both tools agree on basic open/closed port state — the real difference between them was operational, not result-based: Metasploit's raw-packet scanner failed outright when the VM's network interface had no IPv4 address, while Nmap was unaffected, showing that a scanner's dependency on OS networking is itself worth checking when a "scan" appears to fail. Lab C went a level deeper than simple port scanning, showing that raw packet captures and vulnerability scan reports can hide meaningful data in places a quick look wouldn't catch — a flag encoded in a single outlier ICMP payload, a pivot hidden inside a legitimately-downloaded file over FTP, and TTL values that fingerprint an OS without needing a full port scan at all. The clearest remediation priorities to come out of this lab are patching the Windows 7 SMB host against EternalBlue (the single highest-risk finding across the exercise) and upgrading the outdated vsftpd/OpenSSH/Apache versions identified in Question 3, since all of them have well-known, exploitable CVEs with public tooling already available.
