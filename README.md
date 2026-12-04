# Lab 6: Network Scanning — Nmap & Metasploit

This lab covers two tools used for host/port discovery: **Nmap** (Lab A) run directly from the command line, and the **Metasploit Framework's `portscan/syn` auxiliary module** (Lab B), which performs the same kind of raw SYN scanning but from inside `msfconsole`.

---

# Lab A: Nmap

**Methodology:** Environment setup → stand up a test target → scan it with increasing detail → test scan techniques against both a local and a public target → save results.

## 1. Environment Setup

The lab was carried out inside a Kali Linux VM (VirtualBox), which comes with Nmap pre-installed.

![Kali Linux desktop running in VirtualBox](./lab6-screenshots/a01-kali-desktop.png)

*Figure A1: Kali Linux VM running inside VirtualBox, used as the attacker machine for this lab.*

A routine package update was attempted first, but failed to resolve `http.kali.org` — this is expected in an isolated/offline lab VM and does not affect the scanning exercises below, since Nmap itself was already installed.

![sudo apt update failing to resolve the Kali mirror](./lab6-screenshots/a02-apt-update.png)

*Figure A2: `sudo apt update` fails to resolve `http.kali.org` due to no external network access — not a blocker for this lab.*

## 2. Standing Up a Test Target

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

## 3. Basic Port Scan

The simplest possible scan checks just the one known port, to confirm Nmap can see the service at all.

```bash
nmap -p 8000 localhost
```

![Basic Nmap scan of port 8000 on localhost, showing it open](./lab6-screenshots/a05-nmap-basic-scan.png)

*Figure A5: Port 8000 is reported `open`, service guessed generically as `http-alt`.*

## 4. Service/Version Detection (`-sV`)

To identify exactly what's running behind the open port (not just that it's open), the `-sV` flag was added to actively probe the service and fingerprint its version.

```bash
nmap -sV -p 8000 localhost
```

![Nmap -sV scan identifying SimpleHTTPServer 0.6 on Python 3.14.7](./lab6-screenshots/a06-nmap-sV-version-scan.png)

*Figure A6: Version detection correctly identifies the service as `SimpleHTTPServer 0.6 (Python 3.14.7)` — exactly matching the server started in Step 2.*

## 5. Verbose Output (`-v`)

Running the same scan with `-v` shows the scan phases as they happen (e.g. the SYN stealth scan step), which is useful for understanding what Nmap is doing under the hood rather than just the final result.

```bash
nmap -v -p 8000 localhost
```

![Verbose Nmap scan showing the SYN stealth scan phase and packet counts](./lab6-screenshots/a07-nmap-verbose-scan.png)

*Figure A7: Verbose mode reveals the SYN Stealth Scan phase, and reports exactly 1 packet sent / 2 received.*

## 6. TCP Connect Scan (`-sT`)

Unlike the default SYN ("half-open") scan, `-sT` completes a full TCP three-way handshake with the target. This is slower and more easily logged by the target, but doesn't require raw-socket/root privileges the way a SYN scan does.

```bash
nmap -sT -p 8000 localhost
```

![TCP connect scan confirming port 8000 open](./lab6-screenshots/a08-nmap-sT-connect-scan.png)

*Figure A8: `-sT` confirms the same result (port 8000 open) using a full connect-scan instead of a SYN scan.*

## 7. Scanning a Port Range

To check what else might be listening locally, the first 1000 ports were scanned instead of just 8000.

```bash
nmap -p 1-1000 localhost
```

![Scanning ports 1-1000 on localhost, showing none open in that range](./lab6-screenshots/a09-nmap-port-range-local.png)

*Figure A9: All 1000 scanned ports are closed — the web server on port 8000 falls outside this range, confirming nothing else is listening locally within 1–1000.*

## 8. Scanning a Public Target (`scanme.nmap.org`)

To practice scanning something outside the local machine, Nmap's official public test target (`scanme.nmap.org`, provided by the Nmap project specifically for learners to scan) was used.

```bash
nmap -p 1-100 scanme.nmap.org
```

![Nmap scan of scanme.nmap.org showing SSH and HTTP open](./lab6-screenshots/a10-nmap-scanme-range.png)

*Figure A10: `scanme.nmap.org` resolves to `45.33.32.156` and shows two open ports: `22/tcp` (ssh) and `80/tcp` (http).*

Widening the range to 1–1000 against the same public host was noticeably slower, since it's a real network scan rather than a local loopback one — Nmap's live timing stats show the scan progressing over roughly a minute:

```bash
nmap -p 1-1000 scanme.nmap.org
```

![Nmap scan of scanme.nmap.org across ports 1-1000, showing timing stats mid-scan](./lab6-screenshots/a11-nmap-scanme-timing.png)

*Figure A11: A wider port range against a real remote host takes measurably longer — Nmap's `--stats-every` style output shows the SYN Stealth Scan still in progress after over a minute.*

## 9. Reviewing Nmap's Options (`--help`)

To understand the other scan types and flags available, Nmap's built-in help/usage reference was reviewed.

```bash
nmap --help
```

![Nmap help output listing scan types, timing, and output options](./lab6-screenshots/a12-nmap-help.png)

*Figure A12: Reference output listing target specification, host discovery flags (`-Pn`, `-sn`), scan techniques (`-sS`, `-sT`, `-sU`...), and version-detection options — used to choose the flags demonstrated in the rest of this lab.*

## 10. Skipping Host Discovery (`-Pn`)

`-Pn` tells Nmap to treat the host as online and skip the initial ping/discovery step entirely, scanning the given ports directly. This is useful against hosts that block ping probes (ICMP), which would otherwise cause Nmap to report them as "down" even though they're reachable.

```bash
nmap -Pn -p 1-100 scanme.nmap.org
```

![Nmap scan with -Pn against scanme.nmap.org, skipping host discovery](./lab6-screenshots/a13-nmap-Pn-no-ping.png)

*Figure A13: With host discovery skipped, Nmap goes straight to the port scan and returns the same result (SSH + HTTP open) in slightly more time, since it no longer confirms liveness first.*

## 11. Saving Results to a File (`-oN`)

Finally, a scan was run with Nmap's normal-format output flag, saving the results to a file for later reference instead of only printing them to the terminal.

```bash
nmap -sV -p 8000 -oN labA-result.txt 127.0.0.1
cat labA-result.txt
```

![Nmap scan output saved to labA-result.txt and displayed with cat](./lab6-screenshots/a14-nmap-output-file.png)

*Figure A14: The scan output is written to `labA-result.txt`, including a header/footer with the exact command and timestamp — confirmed by `cat`-ing the file afterward.*

### Lab A Summary

| Step | Flag(s) | Purpose |
| --- | --- | --- |
| Basic scan | `-p` | Check if a specific port is open |
| Version detection | `-sV` | Identify the service/version behind an open port |
| Verbose | `-v` | Show scan phases and packet-level detail |
| Connect scan | `-sT` | Full TCP handshake scan (no raw-socket privilege needed) |
| Port range | `-p 1-1000` | Scan many ports at once |
| Public target | (none) | Practice scanning a real external host safely (`scanme.nmap.org`) |
| Help reference | `--help` | Review available scan types/options |
| Skip host discovery | `-Pn` | Scan hosts that block ping/ICMP |
| Save output | `-oN <file>` | Keep scan results for later review/reporting |

---

# Lab B: Metasploit `portscan/syn`

**Methodology:** Locate the module → configure it → run it (hit a network error) → diagnose and fix the network issue → re-run successfully → review module detail.

## 1. Locating the Port Scanner Module

Inside `msfconsole`, modules can be found with `search`. Searching for "portscan" surfaces several scanner modules, including the one used for this lab: `auxiliary/scanner/portscan/syn`.

```
msf > search portscan
```

![msfconsole search results for portscan modules](./lab6-screenshots/b01-msf-search-portscan.png)

*Figure B1: Search results list several port-scanning modules, including FTP bounce, NAT-PMP, SAP router, Xmas, ACK, TCP connect, and the SYN scanner used here.*

## 2. Selecting the Module and Reviewing Options

The SYN scanner module was selected with `use`, and its configurable options were listed with `show options`.

```
use auxiliary/scanner/portscan/syn
show options
```

![Using the SYN port scanner module and showing its options](./lab6-screenshots/b02-msf-use-syn-module.png)

*Figure B2: Key options include `RHOSTS` (target host(s), required but blank by default), `PORTS` (default `1-10000`), and `THREADS` (default `1`).*

## 3. Configuring the Module

The target (`RHOSTS`), port (`PORTS`), and thread count (`THREADS`) were set to scan the same local web server from Lab A (port 8000 on localhost), with more threads for a faster scan.

```
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
show options
```

![Setting RHOSTS, PORTS and THREADS, then confirming with show options](./lab6-screenshots/b03-msf-set-options.png)

*Figure B3: Options now show `RHOSTS 127.0.0.1`, `PORTS 8000`, `THREADS 20` — ready to run.*

## 4. First Run — Network Error

Running the module at this point failed, because the VM's network adapter (`eth0`) had no IPv4 address assigned, which the underlying packet-capture library (`Pcaprub`) needs in order to send raw SYN packets.

```
run
```

![Module run failing with "unable to get IP: eth0: no IPv4 address assigned"](./lab6-screenshots/b04-msf-run-fails-no-ip.png)

*Figure B4: The run fails with a `Pcaprub` error — `eth0: no IPv4 address assigned` — meaning a raw SYN scan can't go out over an interface with no IP.*

## 5. Diagnosing the Network Issue

To confirm the error, the VM's network interfaces were checked directly: `eth0` is `UP` but has no IPv4 address, while only the loopback interface (`127.0.0.1`) has one.

```
ip link
ip -br -4 addr
```

![ip link and ip -br -4 addr confirming eth0 has no IPv4 address](./lab6-screenshots/b05-ip-link-troubleshoot.png)

*Figure B5: `eth0` is up but has no IPv4 line in the `-4 addr` output — only `lo` (`127.0.0.1/8`) is listed, confirming the DHCP assignment hadn't completed.*

The NetworkManager service logs were checked next, which showed `eth0` had activated and reached a connected state earlier, but a later DHCP renewal attempt had stalled with no lease granted — explaining why the interface was up but still had no address at the time of the scan.

```
journalctl -u NetworkManager
```

![NetworkManager service logs showing a DHCP transaction that began but no lease was granted](./lab6-screenshots/b06-networkmanager-log.png)

*Figure B6: The log shows `dhcp4 (eth0): activation: beginning transaction` followed by `state changed no lease` — the interface never actually got a usable IPv4 address at that point.*

**Fix:** restarting/renewing the network connection resolved this, after which `eth0` obtained an address on the VirtualBox NAT network (`10.0.2.15`).

## 6. Re-Configuring and Re-Running

With a working IP now assigned, the module's `RHOSTS` was updated to the new address and the scan was reconfigured.

```
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
show options
```

![Options updated with the new working RHOSTS of 10.0.2.15](./lab6-screenshots/b07-msf-set-rhosts-fixed.png)

*Figure B7: `RHOSTS` is now `10.0.2.15`, matching the newly assigned interface address.*

```
run
```

![Module run completing successfully this time](./lab6-screenshots/b08-msf-run-succeeds.png)

*Figure B8: The scan now completes cleanly — "Scanned 1 of 1 hosts (100% complete)" with no Pcaprub error.*

**Result:** the network misconfiguration was identified and resolved, and the SYN scan ran successfully once the interface had a valid IPv4 address.

## 7. Verbose Mode and Module Info

Finally, `VERBOSE` was enabled to get more detailed output on subsequent runs, and `info` was used to review the module's full documentation (its purpose, author, rank, and options) directly inside `msfconsole`.

```
set VERBOSE true
run
info
```

![Setting VERBOSE true, running again, then showing full module info](./lab6-screenshots/b09-msf-verbose-and-info.png)

*Figure B9: `info` confirms this is the "TCP SYN Port Scanner" module (`auxiliary/scanner/portscan/syn`), by kris katterjohn, which "Enumerate[s] open TCP services using a raw SYN scan" — matching the behavior observed throughout this lab.*

### Lab B Summary

| Step | Action | Result |
| --- | --- | --- |
| Search | `search portscan` | Found `auxiliary/scanner/portscan/syn` among other port scanners |
| Configure | `use` + `set RHOSTS/PORTS/THREADS` | Module ready to target `127.0.0.1:8000` |
| Run (1st attempt) | `run` | Failed — `eth0` had no IPv4 address |
| Diagnose | `ip link`, `ip -br -4 addr`, NetworkManager logs | Confirmed `eth0` was up but unassigned; DHCP had stalled |
| Reconfigure | `set RHOSTS 10.0.2.15` | Target updated to the newly assigned interface IP |
| Run (2nd attempt) | `run` | Succeeded — scan completed 100% |
| Review | `set VERBOSE true`, `info` | Confirmed module behavior and documentation |

---

## Key Takeaways

- **Nmap's flags change *how* a scan behaves**, not just what it reports: `-sT` vs. the default SYN scan trades stealth for not needing raw-socket privileges; `-Pn` trades a liveness check for reaching hosts that block ping.
- **`-sV` and `-v` add meaningfully different detail**: `-sV` identifies *what* is running, `-v` shows *how* the scan itself is progressing.
- **A public, intentionally scannable target** (`scanme.nmap.org`) is useful for practicing against a real remote host without needing permission from or risking an unauthorized scan of someone else's system.
- **Metasploit's `portscan/syn` module performs raw SYN scanning like Nmap**, but depends on the OS network stack having a valid IP bound to the interface — a misconfigured or not-yet-leased network adapter will break it even though the module and target are both configured correctly.
- **Reading the actual error message** (`Pcaprub error: eth0: no IPv4 address assigned`) and checking it against `ip addr`/service logs is what correctly diagnosed this as a network issue, not a Metasploit or targeting issue.

## Tools Used

- `nmap`
- `python3 -m http.server`
- `msfconsole` (Metasploit Framework)
- `ip link` / `ip addr`
- `journalctl` (NetworkManager logs)

---

*Writeup based on a personal lab exercise covering Nmap and Metasploit port scanning, for educational / learning purposes.*
