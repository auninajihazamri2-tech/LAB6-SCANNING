# Lab 6: Scanning

| | |
|---|---|
| **Name** | YOUR NAME |
| **Class** | YOUR CLASS |
| **Course** | IKB21403 Vulnerability Analysis |
| **Lab** | Lab 6 – Scanning (Individual) |
| **Submission due** | 4 December 2026 |

> **Scope and authorisation.** The active scans in Labs A and B were only run against my own Kali VM (`localhost` / `10.0.2.15`) and `scanme.nmap.org` (`45.33.32.156`), a host the Nmap project provides for people to practise on. Lab C was done offline on the three files given on the VLE: `packet1.pcap`, `packet2.pcap` and `Network_Scan.nessus`. I did not scan any other system.

## Table of Contents

1. [Introduction and Environment](#1-introduction-and-environment)
2. [Lab A – Nmap](#2-lab-a--nmap)
3. [Lab B – Metasploit Port Scanning](#3-lab-b--metasploit-port-scanning)
4. [Lab C – File Analysis](#4-lab-c--file-analysis)
   - [Question 1 – packet1.pcap](#question-1--packet1pcap)
   - [Question 2 – packet2.pcap](#question-2--packet2pcap)
   - [Question 3 – Interpreting an Nmap output](#question-3--interpreting-an-nmap-output)
   - [Question 4 – OS fingerprinting with TTL](#question-4--os-fingerprinting-with-ttl)
   - [Question 5 – Nessus and Ghostcat](#question-5--nessus-and-ghostcat)
5. [Overall Findings and Conclusion](#5-overall-findings-and-conclusion)

---

## 1. Introduction and Environment

Scanning is the stage where an assessor stops guessing about a target and starts measuring it: which hosts are alive, which ports answer, which services sit behind those ports, and which of them look weak. In this lab I practised that stage in three ways. In **Lab A** I used Nmap with different scan options. In **Lab B** I repeated a port scan with the Metasploit Framework and compared it with Nmap. In **Lab C** I analysed files that came from scans and captures (two packet captures, an Nmap result, TTL values and a Nessus export).

| Item | Value |
|---|---|
| Operating system | Kali Linux 2026.3 (VirtualBox VM) |
| Network interfaces | `lo` = `127.0.0.1/8`, `eth0` = `10.0.2.15/24` |
| Tools | Nmap 7.99, Metasploit Framework 6.5.3-dev, Wireshark, `tshark`, `strings`, `xxd`, `base64`, `searchsploit`, Nessus Essentials, dCode |
| Local test service | Python `http.server` on TCP port `8000` |
| Practice target | `scanme.nmap.org` (`45.33.32.156`) |
| Lab files | `packet1.pcap`, `packet2.pcap`, `Network_Scan.nessus` |

---

## 2. Lab A – Nmap

### 2.1 Preparing Kali and the test web server

**Goal:** get a service running on my own machine that I can scan safely.

First I refreshed the package list so the tools were up to date.

```bash
sudo apt update
```

![apt update on Kali](screenshots/A01-apt-update.png)

*Figure A1 – `sudo apt update` fetched 77.7 MB of package data and reported that 1285 packages can be upgraded.*

**Explanation:** This confirmed the VM had working internet access and a current package index before I started. I did not upgrade the packages because that was not needed for the lab.

Next I made the working folders, created a small web page and started Python's built-in web server on port 8000.

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![Creating folders and starting the HTTP server](screenshots/A02-lab-folder-and-server.png)

*Figure A2 – Folders created and the server started: "Serving HTTP on 0.0.0.0 port 8000".*

**Explanation:** `0.0.0.0` means the server listens on every interface of the VM, not only on localhost. This is important later, because it is the reason Nmap and Metasploit can also reach it through `10.0.2.15`. I left this terminal running and opened a second terminal for the scans.

### 2.2 Scanning port 8000 with different options

**Goal:** see how the output changes when the scan options change.

```bash
nmap -p 8000 localhost
nmap -sV -p 8000 localhost
nmap -v -p 8000 localhost
nmap -sT -p 8000 localhost
```

#### Basic scan: `nmap -p 8000 localhost`

![Basic nmap scan](screenshots/A03-nmap-basic-8000.png)

*Figure A3 – Port 8000 is open and Nmap labels it `http-alt`.*

**Explanation:** The result is `8000/tcp open http-alt`. Nmap only looked up port 8000 in its table of well-known ports, so `http-alt` is a guess from the port number, not something it confirmed from the service.

#### Version detection: `-sV`

![nmap -sV](screenshots/A04-nmap-sV.png)

*Figure A4 – Version detection identified `SimpleHTTPServer 0.6 (Python 3.14.7)`.*

**Explanation:** With `-sV` Nmap actually talks to the service and reads its reply, so it identified the real software and version instead of guessing. The scan took 6.49 seconds, which is much slower than the 0.09 seconds of the basic scan. That is the cost of the extra probing.

#### Verbose scan: `-v`

![nmap -v](screenshots/A05-nmap-v.png)

*Figure A5 – Verbose output: "Initiating SYN Stealth Scan", "Discovered open port 8000/tcp", and "Raw packets sent: 1 (44B) | Rcvd: 2 (88B)".*

**Explanation:** The open or closed result did not change. What `-v` adds is a view into what Nmap is doing. It shows that the default scan type was a **SYN (stealth) scan**, and that it needed only one packet out and two packets back to decide the port was open.

#### TCP connect scan: `-sT`

![nmap -sT](screenshots/A06-nmap-sT.png)

*Figure A6 – The TCP connect scan also reports `8000/tcp open http-alt`.*

**Explanation:** `-sT` completes the full three-way handshake like a normal application would. The result is the same as the SYN scan, but this method is noisier because the target sees a complete connection, so it is more likely to be logged.

#### What the web server saw

![HTTP server log during the scans](screenshots/A07-http-server-log.png)

*Figure A7 – The Python server terminal: `GET /`, several `404` errors, a `501` for `POST /sdk`, and a `ConnectionResetError`.*

**Explanation:** The server log is a record of my scans from the target's point of view. The odd requests (`/nmaplowercheck…`, `/evox/about`, `/HNAP1`, `POST /sdk`) are test probes sent by `-sV`. The `ConnectionResetError` appeared when Nmap closed a connection abruptly. This shows that version detection leaves a clear footprint in the target's logs, while a plain port scan barely touches the service.

**Summary of the differences**

| Option | Result for port 8000 | What changed |
|---|---|---|
| `-p` (default SYN scan) | open, `http-alt` | Fast, service name is only guessed |
| `-sV` | open, `SimpleHTTPServer 0.6 (Python 3.14.7)` | Real service and version found, slower |
| `-v` | open, `http-alt` | Same result with more detail on the scan |
| `-sT` | open, `http-alt` | Full connection, same result, easier to detect |

### 2.3 Scanning a second site: scanme.nmap.org

**Goal:** repeat the scans on one other target, using the first 100 ports and ports 1–1000.

I used `scanme.nmap.org` because its owners allow Nmap practice scans.

```bash
nmap --top-ports 100 scanme.nmap.org
```

![scanme top 100 ports](screenshots/A08-scanme-top100.png)

*Figure A8 – The 100 most common ports on `scanme.nmap.org` (`45.33.32.156`).*

**Explanation:** Port **22 (ssh)** and port **80 (http)** are open. Nine ports answered as **closed** (53, 135, 139, 443, 445, 587, 1720, 1723, 3389) and 89 showed as **filtered**. The difference matters. *Closed* means the host replied that nothing is listening there. *Filtered* means no reply came back at all, which usually means a firewall is dropping the packets, so Nmap cannot tell whether the port is open.

```bash
nmap -p 1-1000 scanme.nmap.org
```

![The 1-1000 scan stalling](screenshots/A09-scanme-1-1000-stalled.png)

*Figure A9 – The first attempt at ports 1–1000 had been running for over an hour (1:10:17 elapsed) and kept saying "99.99% done".*

**Explanation:** This scan did not finish. Nmap warned that it was "giving up on port because retransmission cap hit (10)". The server was dropping many of my probes, so Nmap kept waiting and retrying. I stopped it with Ctrl+C. This was not a mistake in the command. It showed that a heavily filtered target can make a normal scan very slow.

To fix it I limited the retries and set a time limit for the host.

```bash
nmap -p 1-1000 --max-retries 1 --host-timeout 3m scanme.nmap.org
```

![The limited 1-1000 scan](screenshots/A10-scanme-1-1000-limited.png)

*Figure A10 – Same range with `--max-retries 1 --host-timeout 3m`: finished in 11.84 seconds.*

**Explanation:** Result: 22/tcp (ssh) and 80/tcp (http) open, 656 closed and 342 filtered. That matches the top-100 scan, so the same two services are exposed. `--max-retries 1` stops Nmap from resending probes to ports that do not answer, and `--host-timeout` caps the total time. The trade-off is that a very slow or lossy network could make Nmap miss an open port, so these options suit practice scans more than careful assessments.

Then I tried the aggressive option, which combines OS detection, version detection, default scripts and traceroute.

```bash
nmap -A --max-retries 1 --host-timeout 4m scanme.nmap.org
```

![nmap -A on scanme](screenshots/A11-scanme-aggressive.png)

*Figure A11 – Aggressive scan results for `scanme.nmap.org`.*

**Explanation:** `-A` gave a lot more than the plain scans:

- **Port 22** was reported as `tcpwrapped`, together with the SSH host keys (DSA 1024, RSA 2048, ECDSA 256 and ED25519 256). `tcpwrapped` means the connection was accepted and then closed, so Nmap could not read the SSH banner.
- **Port 80** is **Apache httpd 2.4.7 (Ubuntu)** with the page title "Go ahead and ScanMe!".
- **Port 9929** is open and identified as `nping-echo`.
- **OS detection** did not find an exact match. The guesses (VirtualBox, Slirp, AT&T devices) are not reliable, and Nmap itself says the test conditions were not ideal. The traceroute shows only one hop, which makes sense because my VM sits behind VirtualBox's NAT, so the first hop is the virtual router.

The scan finished in 32.89 seconds. It gives the most information, but it is also the slowest and the most visible to the target.

| Scan on scanme.nmap.org | What it gave | Cost |
|---|---|---|
| `--top-ports 100` | Open, closed and filtered state for the 100 common ports | Very fast (6.75 s) |
| `-p 1-1000` (limited) | The same open ports across a wider range | Fast with limits, but the unlimited run stalled |
| `-A` | Versions, SSH keys, OS guess, traceroute | Slowest and noisiest |

### 2.4 Exploring Nmap's other features

```bash
nmap --help
```

![nmap --help part 1](screenshots/A12-nmap-help-1.png)

*Figure A12 – First part of the help output: target specification, host discovery, scan techniques, port specification and version detection.*

![nmap --help part 2](screenshots/A13-nmap-help-2.png)

*Figure A13 – Second part: timing, firewall/IDS evasion options, output formats (`-oN`, `-oX`, `-oG`, `-oA`), miscellaneous options and examples.*

**Explanation:** The help page shows how much more Nmap can do than I used. Examples that I noted are `-Pn` (skip host discovery when a host blocks ping), `-sU` (UDP scan), `-sS` / `-sT` / `-sA` (different TCP scan techniques), `-F` (fast mode), `-O` (OS detection), `-sC` (default scripts) and `-oA` (save results in all formats, useful for a report).

### 2.5 Lab A conclusion

Port 8000 on my own VM was open in every scan, and the results only differed in how much detail they gave and how noisy they were. The scans of `scanme.nmap.org` showed that SSH and HTTP are exposed and that the way a target filters traffic can change how long a scan takes. The most useful lesson was that the scan type and its options decide how much I learn and how visible I am.

---

## 3. Lab B – Metasploit Port Scanning

**Goal:** use Metasploit's SYN port scanner against the same target and port used in Nmap, then compare the results. The target is my own VM on `10.0.2.15`, port `8000`, with the Python server from Lab A still running.

### 3.1 Finding my IP address

```bash
ip a
```

![ip a output](screenshots/B01-ip-a.png)

*Figure B1 – `eth0` has the address `10.0.2.15/24`; `lo` is `127.0.0.1/8`.*

**Explanation:** I needed my real interface address because I wanted to scan the VM through its network address and not only through the loopback address.

### 3.2 Starting Metasploit and finding the scanner

```bash
sudo msfconsole
search portscan
```

![msfconsole loaded](screenshots/B02-msfconsole.png)

*Figure B2 – Metasploit Framework 6.5.3-dev loaded (2,684 exploits, 1,352 auxiliary modules).*

![search portscan](screenshots/B03-search-portscan.png)

*Figure B3 – `search portscan` lists the scanner modules, including `auxiliary/scanner/portscan/syn` (TCP SYN Port Scanner) and `auxiliary/scanner/portscan/tcp` (TCP Port Scanner).*

**Explanation:** The lab asks for the SYN scan, which is a stealthy way to find open TCP ports. It sends a SYN, and if a SYN/ACK comes back the port is open, but the scanner never completes the connection.

### 3.3 Configuring and running the SYN scan

```
use auxiliary/scanner/portscan/syn
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
show options
run
```

![SYN scanner options](screenshots/B04-syn-options.png)

*Figure B4 – Module options: `RHOSTS 10.0.2.15`, `PORTS 8000`, `THREADS 20` (the defaults `BATCHSIZE 256` and `TIMEOUT 500` were unchanged).*

![SYN scan result](screenshots/B05-syn-run.png)

*Figure B5 – The scan ended with "Scanned 1 of 1 hosts (100% complete)" and "Auxiliary module execution completed", but no open port was printed.*

**Explanation:** This is the result that surprised me. The module finished without errors, but it did not report port 8000 as open, even though I knew the server was running. The `pcaprub` warning above the result is only a Ruby warning and is not the cause. I think the likely reason is that this scanner works by capturing packets, and it can miss the replies when it scans the machine's own address. I did not prove that cause, so I verified the port with other tools instead of trusting the silent result.

### 3.4 Verifying the port with other tools

```bash
ss -ltnp | grep 8000
nmap -p 8000 10.0.2.15
```

![ss showing port 8000 listening](screenshots/B06-ss-listening.png)

*Figure B6 – `LISTEN 0 5 0.0.0.0:8000` with the process `python3`.*

![nmap on 10.0.2.15](screenshots/B07-nmap-10.0.2.15.png)

*Figure B7 – `8000/tcp open http-alt` on `10.0.2.15`.*

**Explanation:** `ss` proves that something is listening on port 8000 (the Python server), and Nmap reports the same port as open on the same IP. So the port really was open and the SYN module simply did not show it.

I then ran Metasploit's TCP connect scanner with the same settings.

```
use 3
set RHOST 10.0.2.15
set PORTS 8000
set THREADS 20
show options
run
```

![TCP scanner options and result](screenshots/B08-tcp-options-run.png)

*Figure B8 – `[+] 10.0.2.15:8000 - TCP OPEN` followed by "Scanned 1 of 1 hosts (100% complete)".*

**Explanation:** The TCP scanner opens a real connection to the port, and it found port 8000 open straight away. (`RHOST` is an alias of `RHOSTS`, so the setting was accepted.)

### 3.5 Is the result the same as Nmap?

| Tool | Port 8000 on 10.0.2.15 | Extra information |
|---|---|---|
| Nmap (`-p`) | open | Service name `http-alt` (version with `-sV`) |
| Metasploit `portscan/tcp` | open | Port state only |
| Metasploit `portscan/syn` | **nothing reported** | Port state only |
| `ss -ltnp` | listening (`python3`) | Process that owns the port |

**Answer:** Partly. Nmap and the Metasploit TCP scanner agree that port 8000 is open. The Metasploit SYN scanner did not report it in my environment, so it was not the same. Nmap also says more about the service, while Metasploit only reports the state of the port. The main lesson is that a scan result should be checked with a second tool, especially when a result is empty, because "no output" does not mean "closed".

---

## 4. Lab C – File Analysis

For Lab C I worked with the three files from the VLE. I first checked that they were in the `Downloads` folder on Kali.

```bash
cd ~/Downloads
ls
```

![Lab files in Downloads](screenshots/C01-files.png)

*Figure C1 – `Network_Scan.nessus`, `packet1.pcap` and `packet2.pcap` are present.*

### Question 1 – packet1.pcap

**Task:** analyse `packet1.pcap` and find the flag.

I opened the capture in Wireshark with the `icmp` filter.

```bash
wireshark packet1.pcap &
```

![packet1 in Wireshark](screenshots/C02-packet1-wireshark.png)

*Figure C2 – 41 packets, all ICMP echo requests and replies between `172.24.20.31` and `171.64.20.62`.*

**Explanation:** At first sight it is only a normal series of pings. A flag in a ping capture has to be hidden in the ICMP payload, so I looked at the data of a normal packet first.

![ICMP data of packet 1](screenshots/C03-packet1-icmp-data.png)

*Figure C3 – Packet 1: the ICMP Data field is 48 bytes.*

**Explanation:** A normal Linux ping sends a timestamp followed by the padding `10 11 12 13 … 37`. Packet 1 follows exactly that pattern, so nothing is hidden in it. Instead of clicking through all 41 packets, I used `tshark` to print the length and payload of every packet.

```bash
tshark -r packet1.pcap -Y icmp -T fields -e frame.number -e frame.len -e data.data
```

![tshark packets 1-22](screenshots/C04-packet1-tshark-1.png)

*Figure C4 – Packets 1–22: all are 98 bytes with the same payload.*

![tshark packets 22-41](screenshots/C05-packet1-tshark-2.png)

*Figure C5 – Packet 37 is the odd one out: length 70 and a different payload, `55315644564559794d44497a6532467058326c7a58324e7662327839`.*

**Explanation:** Every packet except number 37 is 98 bytes with the same padding. Packet 37 is shorter and carries different data, so that is where the secret is.

I confirmed the readable text with `strings`.

```bash
strings -n 6 packet1.pcap
```

![strings output](screenshots/C06-packet1-strings.png)

*Figure C6 – Between the repeated padding lines, one readable string appears: `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.*

**Explanation:** The string uses only letters and digits and looks like Base64. I first converted the hex from packet 37 to text, to prove both outputs are the same data, and then decoded the Base64.

```bash
echo "55315644564559794d44497a6532467058326c7a58324e7662327839" | xxd -r -p
echo "U1VDVEYyMDIze2FpX2lzX2Nvb2x9" | base64 -d
```

![Decoding the flag](screenshots/C07-packet1-decode.png)

*Figure C7 – The hex converts to the Base64 string, and the Base64 decodes to the flag.*

> ### Flag 1: `SUCTF2023{ai_is_cool}`

**Interpretation:** The flag was hidden in the payload of one ICMP packet, and the packet could be found because it was 70 bytes long when all the others were 98 bytes. This is an example of a **covert channel**. Ping traffic is rarely inspected, so data can be smuggled inside it, and the Base64 encoding is not protection, it only changes how the text looks.

### Question 2 – packet2.pcap

**Task:** analyse `packet2.pcap` and find the flag.

```bash
wireshark packet2.pcap &
tshark -r packet2.pcap -q -z follow,tcp,ascii,0
tshark -r packet2.pcap -q -z follow,tcp,ascii,2
```

The capture has 794 packets. It starts with ICMP and then contains TCP traffic. I followed the TCP streams one by one.

![Stream 0 and stream 2 in tshark](screenshots/C08-packet2-tshark-streams.png)

*Figure C8 – Stream 0 is a short chat on port 4444 (`Hello`, `How are you?`, `Are you a robot?`). Stream 2 contains one line, a URL: `https://tinyurl.com/yr5zprz4`.*

**Explanation:** Stream 0 (`172.24.20.31:59752` to `171.64.20.62:4444`) is only a short conversation, which reads like a hint that something automated is involved. Stream 2 (`172.24.20.31:42414` to `171.64.20.62:37697`) holds the interesting data. To see how that data was transferred, I looked at the FTP traffic.

![FTP filter in Wireshark](screenshots/C09-packet2-ftp-filter.png)

*Figure C9 – Filter `ftp` (24 packets): `USER anonymous`, `230 Login OK`, `SIZE`, `PASV`, `RETR global_thermonuclear_war.gamerules.txt`, `226 Transfer complete`, `MDTM`, `QUIT`.*

![FTP control stream](screenshots/C10-packet2-ftp-stream.png)

*Figure C10 – Follow TCP Stream on stream 1 (`tcp.stream eq 1`) shows the whole FTP conversation in order.*

**Explanation:** The client logged in with the **anonymous** account, which needs no password, and requested the file `global_thermonuclear_war.gamerules.txt`. The server said the file is **29 bytes** (`213 29`). Then the PASV reply `227 Entering Passive Mode (171,64,20,62,147,65)` told the client where to connect for the data. The port is calculated as 147 × 256 + 65 = **37697**, which is exactly the port of stream 2. This links the FTP commands to the stream that contains the URL. The URL `https://tinyurl.com/yr5zprz4` is 29 characters long, so the "file" is nothing more than that link.

I opened the link in Firefox.

![Club Tux document](screenshots/C11-club-tux.png)

*Figure C11 – A Google Doc titled "Club Tux" containing 12 square, cross and circle symbols.*

**Explanation:** The symbols are drawn on a tic-tac-toe style grid, and the title ("Club Tux") and the chat from stream 0 pointed me toward a grid cipher. I used the Tic-Tac-Toe cipher decoder on dCode, entered the 12 symbols in the same order and decrypted them.

![dCode decoding](screenshots/C12-dcode-tictactoe.png)

*Figure C12 – dCode's Tic-Tac-Toe decoder returns `EXMACHINAAVA`.*

**Explanation:** The decoder cannot know where the words begin and end, so the spaces have to be added by reading the result: **EX MACHINA AVA**. That also fits the Flag 1 theme (`ai_is_cool`), since *Ex Machina* is a film about an AI called Ava.

> ### Flag 2: `SUCTF2023{EX MACHINA AVA}`

**Interpretation:** The flag was not in the FTP data itself. The capture only held a link, and the real message was a cipher in a document behind that link. Two points for a defender: anonymous FTP lets anyone log in without credentials, and FTP is unencrypted, so everything (commands, file name, file content) was readable in the capture.

### Question 3 – Interpreting an Nmap output

The scan result I was given:

```
PORT      STATE  SERVICE       VERSION
21/tcp    open   ftp           vsftpd 2.3.4
22/tcp    open   ssh           OpenSSH 5.3p1
80/tcp    open   http          Apache 2.2.8
139/tcp   open   netbios-ssn
445/tcp   open   microsoft-ds  Windows 7 Professional 7601 Service Pack 1
```

An open port means a service is accepting connections, which is a possible way in. The version numbers matter because old software often has public, well-documented flaws.

#### 1 and 2. What an attacker can do, and the likely vulnerabilities

| Port / Service | What an attacker can do | Likely vulnerability |
|---|---|---|
| **21 – FTP (vsftpd 2.3.4)** | Try anonymous login, guess passwords, read or upload files, sniff logins sent in plain text | **CVE-2011-2523**: a backdoored release of vsftpd 2.3.4 opens a command shell on port 6200 when a username ending in `:)` is sent |
| **22 – SSH (OpenSSH 5.3p1)** | Brute-force or guess passwords, enumerate valid usernames, abuse old weak algorithms | A very old version (2009) that misses many later fixes, for example CVE-2015-5600 (keyboard-interactive brute-force bypass) |
| **80 – HTTP (Apache 2.2.8)** | Enumerate directories and applications, run web attacks (SQL injection, XSS, path traversal), read information leaks, cause denial of service | An end-of-life release with many public CVEs, for example CVE-2011-3192 (Range header denial of service) |
| **139 – NetBIOS-SSN** | List shares, usernames and host names, try null sessions | A legacy protocol that leaks information and widens the attack surface |
| **445 – SMB (Windows 7 SP1)** | Access shares, steal credentials, run code remotely, move to other machines | **MS17-010 / EternalBlue (CVE-2017-0144)** if the system is unpatched. Windows 7 also reached end of support in January 2020 |

#### 3. Highest risk

The **highest risk is port 445 (SMB on Windows 7 SP1)**. EternalBlue lets an attacker run code remotely with no username or password and with SYSTEM rights, and it can spread by itself from machine to machine, which is how WannaCry and NotPetya spread. Port 21 is a close second, because the vsftpd 2.3.4 backdoor also gives instant shell access, but it depends on the exact build being the backdoored one, so I rate it slightly below SMB.

#### 4. Possible attack path

1. **Reconnaissance:** the Nmap scan reveals the open ports and exact versions.
2. **Initial access:** exploit EternalBlue on port 445 to get a SYSTEM shell on the Windows host, or use the vsftpd backdoor on port 21 to get a shell on the Linux host.
3. **Privilege escalation:** SMB already gives SYSTEM; on Linux an attacker would look for local exploits or reused credentials.
4. **Credential harvesting:** dump password hashes, configuration files and web application credentials.
5. **Lateral movement:** reuse the credentials over SMB (139/445) and SSH (22) to reach other machines.
6. **Persistence and impact:** create hidden accounts, install backdoors, steal data, or deploy ransomware.

This is a possible path based only on what is exposed. It is not proof that the host was compromised.

#### 5. Remediation

- **Patch and upgrade:** replace vsftpd 2.3.4, OpenSSH 5.3p1 and Apache 2.2.8 with supported versions, and apply MS17-010 or migrate away from Windows 7.
- **SMB:** disable SMBv1 and block ports 139 and 445 from untrusted networks.
- **FTP:** replace it with SFTP or FTPS and disable anonymous access.
- **SSH:** use key-based login, disable root login, limit access to trusted IP addresses and add brute-force protection such as fail2ban.
- **Apache:** hide version banners, enable only the modules that are needed and consider a web application firewall.
- **Network:** use a firewall that allows only needed ports, segment the network, monitor the logs and rescan after fixing.

### Question 4 – OS fingerprinting with TTL

TTL (Time To Live) is a field in the IP header. The sender sets it, and every router that forwards the packet lowers it by one. Different operating systems start from different default values, so a captured TTL can give a first guess about the sender. I rounded each value up to the nearest common default.

| Initial TTL | Typical system |
|---|---|
| 64 | Linux / Unix-like (also macOS) |
| 128 | Windows |
| 255 | Network devices (for example Cisco routers and switches) |

**Image 1 – TTL = 64**

![TTL 64](screenshots/C13-ttl-64.png)

*Figure C13 – `ping -c5 localhost` returns `ttl=64` on every reply.*

**Answer:** The likely OS is **Linux / Unix**. The ping was sent to `localhost`, so it never passed through a router, which means 64 is the real starting value and has not been reduced.

**Image 2 – TTL = 255**

![TTL 255](screenshots/C14-ttl-255.png)

*Figure C14 – Wireshark shows "Time to live: 255" in the IPv4 header of an ICMP packet from `10.1.4.100` to `10.1.4.4`.*

**Answer:** The likely source is a **network device such as a Cisco router or switch**. 255 is the highest possible TTL, and the capture title mentions a FastEthernet interface, which supports the same conclusion.

**Image 3 – TTL = 128**

![TTL 128](screenshots/C15-ttl-128.png)

*Figure C15 – Ping replies from `192.168.122.239` all show `ttl=128`.*

**Answer:** The likely OS is **Windows**, since 128 is the usual Windows default.

**Limits of this method:** TTL falls by one at every hop, so a value seen far from the sender is a little lower than the original and has to be rounded up. It can also be changed on purpose, so it is only a hint. A stronger check is active fingerprinting such as `nmap -O`.

### Question 5 – Nessus and Ghostcat

**Task:** import `Network_Scan.nessus` into Nessus and analyse the critical or high finding called "Ghostcat".

I imported the file into Nessus Essentials with **My Scans → Import**. The scan is called *My Basic Network Scan*, it covers one host (`192.168.232.139`), and it holds 72 vulnerabilities.

![Imported scan vulnerability list](screenshots/N01-nessus-vuln-list.png)

*Figure N1 – The imported scan with its 72 vulnerabilities, sorted by severity.*

I searched for "Tomcat" to narrow the list.

![Tomcat results](screenshots/N02-nessus-tomcat-filter.png)

*Figure N2 – Three Apache Tomcat results; the HIGH one (CVSS 9.8) is Ghostcat.*

![Ghostcat finding page](screenshots/N03-ghostcat-finding.png)

*Figure N3 – Plugin #134862, "Apache Tomcat AJP Connector Request Injection (Ghostcat)", severity High. The description says a remote, unauthenticated attacker can read web application files and, if file uploads are allowed, upload malicious JSP code and gain remote code execution.*

![Ghostcat output and risk panel](screenshots/N04-ghostcat-output-risk.png)

*Figure N4 – The output table shows `8009 / tcp / ajp13` on `192.168.232.139`; the right-hand panel shows the CVSS scores, the exploit flags and the CVE references.*

I also read the same data directly from the exported file on Kali, and searched Exploit-DB for exploits.

```bash
grep -n "Ghostcat" Network_Scan.nessus | cut -c1-200 | head
grep -A60 'pluginID="134862"' Network_Scan.nessus | grep -E 'port=|protocol=|svc_name|cvss|<cve>|exploit_available' | cut -c1-200
searchsploit ghostcat
```

![Kali grep and searchsploit](screenshots/N05-kali-grep-searchsploit.png)

*Figure N5 – The export confirms `port="8009"`, `protocol="tcp"`, `svc_name="ajp13"`, the CVSS scores, both CVEs and `exploit_available` = true. `searchsploit` lists two Ghostcat exploits.*

**Answers**

| # | Question | Answer | Evidence |
|---|---|---|---|
| 1 | Affected port number | **8009** | Figure N4 and N5 |
| 2 | Affected protocol | **TCP**, service **AJP13** (Apache JServ Protocol) | Figure N4 and N5 |
| 3 | CVSS score | **9.8 (CVSS v3.0 base score)**; the CVSS v2.0 base score is **7.5** | Figure N4 and N5 |
| 4 | Related exploit | **Yes.** Nessus shows *Exploit Available: true* and *Exploited by Nessus: true*. `searchsploit` finds **Exploit-DB 48143** (Python, `multiple/webapps/48143.py`) and **49039** (Metasploit module, `multiple/webapps/49039.rb`) | Figure N4 and N5 |
| 5 | CVE | **CVE-2020-1938** (Ghostcat). The export also lists **CVE-2020-1745** | Figure N4 and N5 |

**Interpretation:**

- **What it is:** Tomcat's AJP connector (port 8009) trusts requests that arrive on it. Ghostcat lets an attacker read files from the web application directory, such as `WEB-INF/web.xml`, which can contain configuration and secrets. If the site also accepts file uploads, the attacker can upload a JSP file and get remote code execution.
- **Severity wording:** The CVSS v3 score of 9.8 falls in the "Critical" range of the CVSS scale, while Nessus labels this finding *High*. The scoring vector `AV:N/AC:L/PR:N/UI:N` explains the high number: it can be attacked over the network, with low complexity, no privileges and no user interaction. Nessus also shows a separate VPR (Vulnerability Priority Rating) of 9.6, which is Tenable's own measure and should not be confused with CVSS.
- **What "exploit available" means:** A working exploit exists and Nessus used its own check to confirm the weakness. It does not mean that anyone actually attacked this host.
- **Fix:** Upgrade Tomcat to 9.0.31, 8.5.51, 7.0.100 or later, and either turn off the AJP connector if it is not needed or require a secret and restrict access to it with a firewall.

---

## 5. Overall Findings and Conclusion

| Part | Main finding |
|---|---|
| Lab A | Port 8000 was open in every scan. `-sV` named the real service (`SimpleHTTPServer 0.6`), `-sT` gave the same result but is easier to detect, and `scanme.nmap.org` exposes SSH (22) and HTTP (80) |
| Lab B | Metasploit's TCP scanner and Nmap agreed that port 8000 is open, but the SYN scanner reported nothing, so the result needed a second tool to confirm |
| Lab C Q1 | `SUCTF2023{ai_is_cool}`, hidden in the one ICMP packet (number 37) that had a different length |
| Lab C Q2 | `SUCTF2023{EX MACHINA AVA}`, found through an anonymous FTP transfer that contained a link to a tic-tac-toe cipher |
| Lab C Q3 | SMB on Windows 7 (EternalBlue) is the highest risk, followed by the vsftpd 2.3.4 backdoor |
| Lab C Q4 | TTL 64 = Linux/Unix, 255 = network device, 128 = Windows, treated as a hint only |
| Lab C Q5 | Ghostcat: port 8009/TCP (AJP13), CVSS v3 9.8, CVE-2020-1938, public exploits exist |

**What I learned**

1. **The scan type controls what you learn.** A basic scan only says whether a port is open. Version detection and aggressive scans show the real software, but they are slower and leave more traces in the target's logs.
2. **Never trust a single tool.** The silent SYN scan in Metasploit would have been a false "closed" if I had not checked with `ss` and Nmap.
3. **Hidden data often sits in normal-looking traffic.** Looking for what is different (here, one packet with a different length) found the flag faster than reading every packet.
4. **Old and exposed services are the real problem.** Every weakness in this lab (FTP backdoor, old SSH and Apache, SMB on Windows 7, Tomcat's AJP port) comes from outdated or unnecessarily exposed software, and the fixes are the same: patch, close what is not needed, and encrypt and restrict what remains.
5. **Scan only with permission.** All active scans were limited to my own VM and the practice host provided by the Nmap project.
