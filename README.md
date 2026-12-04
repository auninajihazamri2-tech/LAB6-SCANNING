# Lab 6: Scanning

| | |
|---|---|
| **Name** | NUR AUNI NAJIHA BINTI MOHD ZAMRI |
| **Student ID** | 52215125840 |
| **Class** | L01-B04 |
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
5. [Summary of Findings](#5-summary-of-findings)
6. [General Conclusion](#6-general-conclusion)
7. [Limitations](#7-limitations)
8. [References](#8-references)

---

## 1. Introduction and Environment

Scanning is the stage where an assessor stops guessing about a target and starts measuring it: which hosts are alive, which ports answer, which services sit behind those ports, and which of them look weak. In this lab I practised that stage in three ways. In **Lab A** I used Nmap with different scan options. In **Lab B** I repeated a port scan with the Metasploit Framework and compared it with Nmap. In **Lab C** I analysed files that came from scans and captures: two packet captures, an Nmap result, TTL values and a Nessus export.

| Item | Value |
|---|---|
| Operating system | Kali Linux 2026.3 (VirtualBox VM, NAT network) |
| Network interfaces | `lo` = `127.0.0.1/8`, `eth0` = `10.0.2.15/24` |
| Tools | Nmap 7.99, Metasploit Framework 6.5.3-dev, Wireshark, `tshark`, `strings`, `xxd`, `base64`, Nessus Essentials (app), dCode |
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

![apt update on Kali](images/labA-01-apt-update.jpeg)

*Figure A1 – `sudo apt update` fetched 77.7 MB of package data and reported that 1285 packages can be upgraded.*

**Explanation:** This confirmed the VM had working internet access and a current package index before I started. I did not upgrade the packages because the lab did not need it.

Next I made the working folders, created a small web page and started Python's built-in web server on port 8000.

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![Creating folders and starting the HTTP server](images/labA-02-http-server.jpeg)

*Figure A2 – Folders created and the server started: "Serving HTTP on 0.0.0.0 port 8000".*

**Explanation:** `0.0.0.0` means the server listens on every interface of the VM, not only on localhost. This matters later, because it is why Nmap and Metasploit can also reach it through `10.0.2.15`. I left this terminal running and opened a second terminal for the scans.

### 2.2 Scanning port 8000 with different options

**Goal:** see how the output changes when the scan options change.

```bash
nmap -p 8000 localhost
nmap -sV -p 8000 localhost
nmap -v -p 8000 localhost
nmap -sT -p 8000 localhost
```

![nmap -p, -sV and -v](images/labA-03-nmap-p-v-sv.jpeg)

*Figure A3 – The basic scan, the version scan (`-sV`) and the verbose scan (`-v`) on `localhost:8000`.*

![nmap -v and -sT](images/labA-04-nmap-v-st.jpeg)

*Figure A4 – The verbose scan and the TCP connect scan (`-sT`).*

**Explanation of each scan:**

- **Basic scan (`-p 8000`):** the result is `8000/tcp open http-alt`. Nmap only looked port 8000 up in its table of well-known ports, so `http-alt` is a guess from the port number, not something it confirmed from the service. It finished in 0.09 seconds.
- **Version detection (`-sV`):** Nmap talked to the service and read its reply, so it identified the real software: `SimpleHTTPServer 0.6 (Python 3.14.7)`. It took 6.49 seconds, which is much slower than the basic scan. That is the cost of the extra probing.
- **Verbose (`-v`):** the open or closed result did not change. What `-v` adds is a view into what Nmap is doing. It shows that the default scan type was a **SYN (stealth) scan**, and that it needed only one packet out and two packets back (`Raw packets sent: 1 (44B) | Rcvd: 2 (88B)`) to decide the port was open.
- **TCP connect (`-sT`):** this completes the full three-way handshake like a normal application would. The result is the same, but this method is noisier because the target sees a complete connection, so it is more likely to be logged.

#### What the web server saw

![HTTP server log during the scans](images/labA-05-http-server-logs.jpeg)

*Figure A5 – The Python server terminal: `GET /`, several `404` errors, a `501` for `POST /sdk`, and a `ConnectionResetError`.*

**Explanation:** The server log is a record of my scans from the target's point of view. The odd requests (`/nmaplowercheck…`, `/evox/about`, `/HNAP1`, `POST /sdk`) are test probes sent by `-sV`. The `ConnectionResetError` appeared when Nmap closed a connection abruptly. This shows that version detection leaves a clear footprint in the target's logs, while a plain port scan barely touches the service.

**Summary of the differences**

| Option | Result for port 8000 | What changed |
|---|---|---|
| `-p` (default SYN scan) | open, `http-alt` | Fast, service name is only guessed |
| `-sV` | open, `SimpleHTTPServer 0.6 (Python 3.14.7)` | Real service and version found, slower |
| `-v` | open, `http-alt` | Same result with more detail on the scan |
| `-sT` | open, `http-alt` | Full connection, same result, easier to detect |

### 2.3 Scanning a second site: scanme.nmap.org

**Goal:** scan one other site with the first 100 ports and with ports 1–1000.

I used `scanme.nmap.org` because its owners allow Nmap practice scans.

```bash
nmap --top-ports 100 scanme.nmap.org
```

![scanme top 100 ports](images/labA-06a-scanme-top100.jpeg)

*Figure A6 – The 100 most common ports on `scanme.nmap.org` (`45.33.32.156`), scanned in 16.11 seconds.*

**Explanation:** Three ports are **open**: **21 (ftp)**, **22 (ssh)** and **80 (http)**. Five ports answered as **closed** (443, 554, 1720, 1723 and 8888) and 92 showed as **filtered**. The difference matters. *Closed* means the host replied that nothing is listening there. *Filtered* means no reply came back at all, which usually means a firewall is dropping the packets, so Nmap cannot tell whether the port is open. When I ran the same scan two days earlier, only ports 22 and 80 were open, so port 21 is new. `scanme.nmap.org` is a shared public machine and its services can change, which is a good reminder that a scan only describes one moment in time.

```bash
nmap -p 1-1000 scanme.nmap.org
```

My first attempt at this scan did not finish. It ran for over an hour, kept saying it was almost done, and Nmap warned that it was "giving up on port because retransmission cap hit (10)". The server was dropping many of my probes, so Nmap kept waiting and retrying. I stopped it with Ctrl+C. This was not a mistake in the command. It showed that a heavily filtered target can make a normal scan very slow.

To fix it I limited the retries and set a time limit for the host.

```bash
nmap -p 1-1000 --max-retries 1 --host-timeout 3m scanme.nmap.org
```

![The limited 1-1000 scan](images/labA-06-scanme-1-1000.jpeg)

*Figure A7 – Ports 1–1000 with `--max-retries 1 --host-timeout 3m`: finished in 11.84 seconds.*

**Explanation:** The result is 22/tcp (ssh) and 80/tcp (http) open, 656 closed and 342 filtered. `--max-retries 1` stops Nmap from resending probes to ports that do not answer, and `--host-timeout` caps the total time. The trade-off is that a very slow or lossy network could make Nmap miss an open port, so these options suit practice scans more than careful assessments.

Then I tried the aggressive option, which combines OS detection, version detection, default scripts and traceroute.

```bash
nmap -A --max-retries 1 --host-timeout 4m scanme.nmap.org
```

![nmap -A on scanme](images/labA-07-scanme-A.jpeg)

*Figure A8 – Aggressive scan results for `scanme.nmap.org`.*

**Explanation:** `-A` gave a lot more than the plain scans:

- **Port 22** was reported as `tcpwrapped`, together with the SSH host keys (DSA 1024, RSA 2048, ECDSA 256 and ED25519 256). `tcpwrapped` means the connection was accepted and then closed, so Nmap could not read the SSH banner.
- **Port 80** is **Apache httpd 2.4.7 (Ubuntu)** with the page title "Go ahead and ScanMe!".
- **Port 9929** is open and identified as `nping-echo`.
- **OS detection** did not find an exact match. The guesses (VirtualBox, Slirp, AT&T devices) are not reliable, and Nmap itself says the test conditions were not ideal. The traceroute shows only one hop, which makes sense because my VM sits behind VirtualBox's NAT, so the first hop is the virtual router.

The scan finished in 32.89 seconds. It gives the most information, but it is also the slowest and the most visible to the target.

| Scan on scanme.nmap.org | What it gave | Cost |
|---|---|---|
| `--top-ports 100` | Open, closed and filtered state for the 100 common ports | Fast (16 s) |
| `-p 1-1000` (limited) | The same open ports across a wider range | Fast with limits, but my first unlimited run stalled |
| `-A` | Versions, SSH keys, OS guess, traceroute | Slowest and noisiest |

### 2.4 Exploring Nmap's other features

```bash
nmap --help
```

![nmap --help part 1](images/labA-08-nmap-help-1.jpeg)

*Figure A9 – First part of the help output: target specification, host discovery, scan techniques, port specification and version detection.*

![nmap --help part 2](images/labA-09-nmap-help-2.jpeg)

*Figure A10 – Second part: timing, firewall/IDS evasion options, output formats (`-oN`, `-oX`, `-oG`, `-oA`), miscellaneous options and examples.*

**Explanation:** The help page shows how much more Nmap can do than I used. Examples I noted are `-Pn` (skip host discovery when a host blocks ping), `-sU` (UDP scan), `-sS` / `-sT` / `-sA` (different TCP scan techniques), `-F` (fast mode), `-O` (OS detection), `-sC` (default scripts) and `-oA` (save results in all formats, useful for a report).

### 2.5 Lab A conclusion

Port 8000 on my own VM was open in every scan, and the results only differed in how much detail they gave and how noisy they were. The scans of `scanme.nmap.org` showed that SSH and HTTP are exposed, that FTP can appear on a target between scans, and that the way a target filters traffic can change how long a scan takes. The most useful lesson was that the scan type and its options decide how much I learn and how visible I am.

---

## 3. Lab B – Metasploit Port Scanning

**Goal:** use Metasploit's SYN port scanner on the same target and port I used with Nmap, then compare the results. I ran it against my own VM (`10.0.2.15`, port `8000`) and against the practice website (`45.33.32.156`, ports `22` and `80`). The Python server from Lab A was still running for the local scan.

### 3.1 Finding my IP address

```bash
ip a
```

![ip a output](images/labB-01-ip-a.png)

*Figure B1 – `eth0` has the address `10.0.2.15/24`; `lo` is `127.0.0.1/8`.*

**Explanation:** I needed my real interface address because I wanted to scan the VM through its network address and not only through the loopback address.

### 3.2 Starting Metasploit and finding the scanner

```bash
sudo msfconsole
search portscan
```

![msfconsole loaded](images/labB-02-msfconsole.png)

*Figure B2 – Metasploit Framework 6.5.3-dev loaded (2,684 exploits, 1,352 auxiliary modules). The "3Kom SuperHack II Logon" box is just one of Metasploit's random start-up banners.*

![search portscan](images/labB-03-search-portscan.png)

*Figure B3 – `search portscan` lists the scanner modules, including `auxiliary/scanner/portscan/syn` (TCP SYN Port Scanner, number 6) and `auxiliary/scanner/portscan/tcp` (TCP Port Scanner, number 5).*

**Explanation:** The lab asks for the SYN scan, which is a stealthy way to find open TCP ports. It sends a SYN, and if a SYN/ACK comes back the port is open, but the scanner never completes the connection.

### 3.3 SYN scan on my own VM

```
use auxiliary/scanner/portscan/syn
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
show options
run
```

![SYN scanner options and run](images/labB-04-syn-options-and-run.png)

*Figure B4 – Module options (`RHOSTS 10.0.2.15`, `PORTS 8000`, `THREADS 20`) and the result: "Scanned 1 of 1 hosts (100% complete)" with no open port printed.*

**Explanation:** The two red "Invalid parameter" lines in the middle are typos I made while typing `show options`. I retyped it correctly, and the options table is below them. The result is the part that surprised me. The module finished without errors, but it did not report port 8000 as open, even though I knew the server was running. The `pcaprub` warning above the result is only a Ruby warning and is not the cause. I think the likely reason is that this scanner works by capturing packets, and it can miss the replies when it scans the machine's own address. I did not prove that cause, so I checked the port with other tools instead of trusting a silent result.

### 3.4 Checking the port with other tools

```bash
ss -ltnp | grep 8000
nmap -p 8000 10.0.2.15
```

![ss and nmap on 10.0.2.15](images/labB-07-ss-and-nmap.jpeg)

*Figure B5 – `ss` shows `LISTEN 0 5 0.0.0.0:8000` with the process `python3`, and Nmap reports `8000/tcp open http-alt` on `10.0.2.15`.*

**Explanation:** `ss` proves that something is listening on port 8000 (the Python server), and Nmap reports the same port as open on the same IP. So the port really was open and the SYN module simply did not show it. I then ran Metasploit's TCP connect scanner with the same settings.

```
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
show options
run
```

![TCP scanner on 10.0.2.15](images/labB-05-tcp-scan.png)

*Figure B6 – `[+] 10.0.2.15:8000 - TCP OPEN` followed by "Scanned 1 of 1 hosts (100% complete)".*

**Explanation:** The TCP scanner opens a real connection to the port, and it found port 8000 open straight away.

### 3.5 SYN scan on the practice website

The lab says to use the same target as in Nmap, so I also ran the SYN scanner against `scanme.nmap.org`, using its IP address from the Lab A scans. I only scanned ports 22 and 80, the two ports that were open in every Nmap scan.

```
use auxiliary/scanner/portscan/syn
set RHOSTS 45.33.32.156
set PORTS 22,80
set THREADS 20
show options
run
```

![SYN scan on scanme.nmap.org](images/labB-06-syn-scanme.png)

*Figure B7 – The SYN scanner reports `TCP OPEN 45.33.32.156:22` and `TCP OPEN 45.33.32.156:80`.*

**Explanation:** This time the SYN scanner worked as expected and printed both open ports. That fits my explanation for the local result: the scanner has no trouble with a remote host, and the silent result earlier was probably caused by scanning my own machine.

### 3.6 Is the result the same as Nmap?

| Target | Nmap | Metasploit SYN | Metasploit TCP |
|---|---|---|---|
| `10.0.2.15`, port 8000 | open (`http-alt`) | **nothing reported** | open |
| `45.33.32.156`, ports 22 and 80 | 22 ssh and 80 http open | **22 and 80 open** | not run |

**Answer:** On the website the result is **the same as Nmap**: both report ports 22 and 80 as open. On my own VM the Metasploit SYN scanner did not agree with Nmap, but the TCP scanner and `ss` did. Nmap also says more about the service (`http-alt`, and `SimpleHTTPServer 0.6` with `-sV`), while Metasploit only reports the state of the port. The main lesson is that a scan result should be checked with a second tool, especially when a result is empty, because "no output" does not mean "closed".

---

## 4. Lab C – File Analysis

For Lab C I worked with the three files from the VLE. I first checked that they were in the `Downloads` folder on Kali.

```bash
cd ~/Downloads
ls
```

![Lab files in Downloads](images/labC-01-downloads-ls.jpeg)

*Figure C1 – `Network_Scan.nessus`, `packet1.pcap` and `packet2.pcap` are present.*

### Question 1 – packet1.pcap

**Task:** analyse `packet1.pcap` and find the flag.

I opened the capture in Wireshark.

```bash
wireshark packet1.pcap &
```

![Launching Wireshark](images/labC-03-packet1-launch.jpeg)

*Figure C2 – Wireshark started from the terminal. The `QDBusError` warning is harmless and does not affect the analysis.*

![packet1 in Wireshark](images/labC-02-packet1-wireshark.jpeg)

*Figure C3 – 41 packets, all ICMP echo requests and replies between `172.24.20.31` and `171.64.20.62`. Packet 1 is selected and its ICMP Data field is visible.*

**Explanation:** At first sight it is only a normal series of pings. A flag in a ping capture has to be hidden in the ICMP payload, so I looked at the data of a normal packet first. A Linux ping sends a timestamp followed by the padding `10 11 12 13 … 37`. Packet 1 follows exactly that pattern, so nothing is hidden in it. Instead of clicking through all 41 packets, I used `tshark` to print the length and payload of every packet.

```bash
tshark -r packet1.pcap -Y icmp -T fields -e frame.number -e frame.len -e data.data
```

![tshark packets 1-22](images/labC-04-packet1-tshark-1.jpeg)

*Figure C4 – Packets 1–22: all are 98 bytes with the same payload.*

![tshark packets 22-41](images/labC-05-packet1-tshark-2.jpeg)

*Figure C5 – Packet 37 is the odd one out: length 70 and a different payload, `55315644564559794d44497a6532467058326c7a58324e7662327839`.*

**Explanation:** Every packet except number 37 is 98 bytes with the same padding. Packet 37 is shorter and carries different data, so that is where the secret is. I confirmed the readable text with `strings`.

```bash
strings -n 6 packet1.pcap
```

![strings output](images/labC-06-packet1-strings.jpeg)

*Figure C6 – Between the repeated padding lines, one readable string appears: `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.*

**Explanation:** The string uses only letters and digits and looks like Base64. I first converted the hex from packet 37 to text, to prove that both outputs are the same data, and then decoded the Base64.

```bash
echo "55315644564559794d44497a6532467058326c7a58324e7662327839" | xxd -r -p
echo "U1VDVEYyMDIze2FpX2lzX2Nvb2x9" | base64 -d
```

![Decoding the flag](images/labC-07-packet1-decode.jpeg)

*Figure C7 – The hex converts to the Base64 string, and the Base64 decodes to the flag. (The `x` in `Nvb2x9` looks like a `×` in the terminal font.)*

> ### Flag 1: `SUCTF2023{ai_is_cool}`

**Interpretation:** The flag was hidden in the payload of one ICMP packet, and I could find that packet because it was 70 bytes long while all the others were 98 bytes. This is an example of a **covert channel**: ping traffic is rarely inspected, so data can be smuggled inside it. The Base64 encoding is not protection, it only changes how the text looks.

### Question 2 – packet2.pcap

**Task:** analyse `packet2.pcap` and find the flag.

```bash
tshark -r packet2.pcap -q -z follow,tcp,ascii,0
tshark -r packet2.pcap -q -z follow,tcp,ascii,2
wireshark packet2.pcap &
```

![tshark stream 0 and stream 2](images/labC-08-packet2-tshark.jpeg)

*Figure C8 – Stream 0 is a short chat on port 4444 (`Hello`, `How are you?`, `Are you a robot?`). Stream 2 contains one line, a URL: `https://tinyurl.com/yr5zprz4`.*

![packet2 in Wireshark](images/labC-09-packet2-wireshark.jpeg)

*Figure C9 – `packet2.pcap` has 794 packets. It starts with ICMP pings and then continues with TCP traffic (packet 15 is the start of the port 4444 connection).*

**Explanation:** Stream 0 (`172.24.20.31:59752` to `171.64.20.62:4444`) is only a short conversation, which reads like a hint that something automated is involved. Stream 2 (`172.24.20.31:42414` to `171.64.20.62:37697`) holds the interesting data. To see how that data was transferred, I looked at the FTP traffic.

![FTP filter in Wireshark](images/labC-11-packet2-ftp-filter.jpeg)

*Figure C10 – Filter `ftp` (24 packets): `USER anonymous`, `230 Login OK`, `SIZE`, `PASV`, `RETR global_thermonuclear_war.gamerules.txt`, `226 Transfer complete`, `MDTM`, `QUIT`.*

![FTP control stream](images/labC-10-packet2-ftp-stream.jpeg)

*Figure C11 – Follow TCP Stream on stream 1 (`tcp.stream eq 1`) shows the whole FTP conversation in order.*

**Explanation:** The client logged in with the **anonymous** account, which needs no password, and requested the file `global_thermonuclear_war.gamerules.txt`. The server said the file is **29 bytes** (`213 29`). Then the PASV reply `227 Entering Passive Mode (171,64,20,62,147,65)` told the client where to connect for the data. The port is calculated as 147 × 256 + 65 = **37697**, which is exactly the port of stream 2. This links the FTP commands to the stream that contains the URL. The URL `https://tinyurl.com/yr5zprz4` is 29 characters long, so the "file" is nothing more than that link. I opened the link in Firefox.

![Club Tux document](images/labC-12-club-tux-doc.jpeg)

*Figure C12 – A Google Doc titled "Club Tux" containing 12 square, cross and circle symbols.*

**Explanation:** The symbols are drawn on a tic-tac-toe style grid, and the title ("Club Tux") and the chat from stream 0 pointed me toward a grid cipher. I used the Tic-Tac-Toe cipher decoder on dCode, entered the 12 symbols in the same order and decrypted them.

![dCode decoding](images/labC-13-tictactoe-decode.jpeg)

*Figure C13 – dCode's Tic-Tac-Toe decoder returns `EXMACHINAAVA`.*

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

![TTL 64](images/labC-14-ttl-64.jpeg)

*Figure C14 – `ping -c5 localhost` returns `ttl=64` on every reply.*

**Answer:** The likely OS is **Linux / Unix**. The ping was sent to `localhost`, so it never passed through a router, which means 64 is the real starting value and has not been reduced.

**Image 2 – TTL = 255**

![TTL 255](images/labC-15-ttl-255.jpeg)

*Figure C15 – Wireshark shows "Time to live: 255" in the IPv4 header of an ICMP packet from `10.1.4.100` to `10.1.4.4`.*

**Answer:** The likely source is a **network device such as a Cisco router or switch**. 255 is the highest possible TTL, and the capture title mentions a FastEthernet interface, which supports the same conclusion.

**Image 3 – TTL = 128**

![TTL 128](images/labC-16-ttl-128.jpeg)

*Figure C16 – Ping replies from `192.168.122.239` all show `ttl=128`.*

**Answer:** The likely OS is **Windows**, since 128 is the usual Windows default.

**Limits of this method:** TTL falls by one at every hop, so a value seen far from the sender is a little lower than the original and has to be rounded up. It can also be changed on purpose, so it is only a hint. A stronger check is active fingerprinting such as `nmap -O`.

### Question 5 – Nessus and Ghostcat

**Task:** import `Network_Scan.nessus` into Nessus and analyse the critical or high finding called "Ghostcat".

I imported the file into the Nessus Essentials app with **My Scans → Import**. The imported scan is called *My Basic Network Scan* and covers one host, `192.168.232.139`.

![Nessus host overview](images/labC-17-nessus-host-overview.jpeg)

*Figure C17 – The imported scan: one host with 9 critical, 7 high, 30 medium, 6 low and 131 informational findings. The scan status is "Imported" and the severity base is CVSS v3.0.*

**Explanation:** The bar next to the host shows how the findings are spread across severities. The question asks about the critical or high findings, so I moved to the Vulnerabilities tab (72 findings in total) and looked for the one named in the task.

![Tomcat findings in Nessus](images/labC-18-nessus-tomcat-group.png.jpeg)

*Figure C18 – The Vulnerabilities tab filtered for "Tomcat". Nessus groups the Apache Tomcat results into one entry labelled MIXED with a count of 3.*

**Explanation:** Searching for "Ghostcat" directly returned nothing, because Nessus searches the group name and not the name of the findings inside it. Searching for "Tomcat" and opening the group showed three findings (High, Medium and Info). The High one, with a CVSS score of 9.8, is Ghostcat.

![Ghostcat finding page](images/labC-19-tomcat-finding.png.jpeg)

*Figure C19 – Plugin #134862, "Apache Tomcat AJP Connector Request Injection (Ghostcat)", severity High. The description says a remote, unauthenticated attacker can read web application files and, if file uploads are allowed, upload malicious JSP code and gain remote code execution.*

**Explanation:** This page shows what the flaw is and how to fix it. The solution is to update the AJP configuration so it requires authorisation, or to upgrade Tomcat to 7.0.100, 8.5.51, 9.0.31 or later.

![Ghostcat output and risk panel](images/labC-20-ghostcat-output-risk.png.jpeg)

*Figure C20 – The output table shows `8009 / tcp / ajp13` on `192.168.232.139`. The right-hand panel shows CVSS v3.0 base score 9.8, CVSS v2.0 base score 7.5, Exploit Available: true, Exploited by Nessus: true, and the references CVE-2020-1938 and CVE-2020-1745.*

**Answers**

| # | Question | Answer | Evidence |
|---|---|---|---|
| 1 | Affected port number | **8009** | Figure C20 |
| 2 | Affected protocol | **TCP**, service **AJP13** (Apache JServ Protocol) | Figure C20 |
| 3 | CVSS score | **9.8 (CVSS v3.0 base score)**; the CVSS v2.0 base score is **7.5** | Figure C20 |
| 4 | Related exploit | **Yes.** Nessus shows *Exploit Available: true*, *Exploit Ease: Exploits are available*, *Exploited by Nessus: true* and an *Exploit Code Maturity* of PoC (proof of concept) | Figure C19 and C20 |
| 5 | CVE | **CVE-2020-1938** (Ghostcat). Nessus also lists **CVE-2020-1745** | Figure C20 |

**Interpretation:**

- **What it is:** Tomcat's AJP connector (port 8009) trusts requests that arrive on it. Ghostcat lets an attacker read files from the web application directory, such as `WEB-INF/web.xml`, which can contain configuration and secrets. If the site also accepts file uploads, the attacker can upload a JSP file and get remote code execution.
- **Severity wording:** A CVSS v3 score of 9.8 falls in the "Critical" range of the CVSS scale, while Nessus labels this finding *High*. The score is so high because the flaw can be attacked over the network, with low complexity, no privileges and no user interaction (`AV:N/AC:L/PR:N/UI:N`). Nessus also shows a separate VPR (Vulnerability Priority Rating) of 9.6, which is Tenable's own measure and should not be confused with CVSS.
- **What "exploit available" means:** A working exploit exists and Nessus used its own check to confirm the weakness. It does not mean that anyone actually attacked this host.
- **Fix:** Upgrade Tomcat to 9.0.31, 8.5.51, 7.0.100 or later, and either turn off the AJP connector if it is not needed or require a secret and restrict access to it with a firewall.

---

## 5. Summary of Findings

| Part | Main finding |
|---|---|
| Lab A | Port 8000 was open in every scan. `-sV` named the real service (`SimpleHTTPServer 0.6`), `-sT` gave the same result but is easier to detect, and `scanme.nmap.org` exposes SSH (22) and HTTP (80), with FTP (21) open in my latest scan |
| Lab B | On the website, the Metasploit SYN scanner and Nmap agreed (22 and 80 open). On my own VM the SYN scanner reported nothing, while the TCP scanner, `ss` and Nmap all showed port 8000 open |
| Lab C Q1 | `SUCTF2023{ai_is_cool}`, hidden in the one ICMP packet (number 37) that had a different length |
| Lab C Q2 | `SUCTF2023{EX MACHINA AVA}`, found through an anonymous FTP transfer that contained a link to a tic-tac-toe cipher |
| Lab C Q3 | SMB on Windows 7 (EternalBlue) is the highest risk, followed by the vsftpd 2.3.4 backdoor |
| Lab C Q4 | TTL 64 = Linux/Unix, 255 = network device, 128 = Windows, treated as a hint only |
| Lab C Q5 | Ghostcat: port 8009/TCP (AJP13), CVSS v3 9.8, CVE-2020-1938, an exploit is available |

---

## 6. General Conclusion

This lab took me through the scanning stage of a vulnerability assessment from three different angles, and the same lessons kept coming back.

First, **the way I scan decides what I learn.** A basic Nmap scan only told me that port 8000 was open and guessed the service from the port number. Adding `-sV` revealed the real software and version, and `-A` added SSH host keys, an Apache version, an OS guess and a traceroute. Every extra piece of detail cost more time and left more traces in the target's logs, as the Python server log showed.

Second, **one tool is never enough.** The Metasploit SYN scanner finished without any error but reported nothing when I scanned my own VM, while Nmap, the Metasploit TCP scanner and `ss` all agreed that the port was open. On the practice website the same SYN scanner worked and matched Nmap. Without a second opinion I could have written down a wrong "closed" result. A scan result is evidence, and it should be checked before it is trusted.

Third, **dangerous data and weaknesses often hide in plain sight.** In Lab C the first flag was a single 70-byte packet among 98-byte pings, and the second flag was behind an anonymous FTP transfer that carried only a link. Finding them meant looking for what was different, not reading everything. In the Nmap interpretation and the Nessus analysis, the serious problems were all outdated or unnecessarily exposed services: vsftpd 2.3.4, an old SSH and Apache, SMB on Windows 7, and Tomcat's AJP port. For every one of them the fix is the same: patch, switch off what is not needed, and encrypt and restrict what remains.

Finally, I learned to keep my claims honest. Several results in this lab are hints and not proof: TTL values, Nmap's OS guesses, and the "likely" reason the SYN scanner stayed silent on my own address. Saying clearly what I observed and what I only suspect is part of writing a useful security report. All active scanning was limited to my own VM and a host that allows practice scans.

---

## 7. Limitations

- **Virtual lab environment.** Labs A and B were run in a Kali VM on VirtualBox behind NAT. The SYN scan of my own VM printed nothing, and I explained this as a likely packet-capture issue when scanning the machine's own address. I did not prove that cause. It was only supported by the SYN scan of `scanme.nmap.org`, which worked.
- **Limited external scanning.** The only external target was `scanme.nmap.org`, which is authorised for practice, and I kept to small port ranges to keep the traffic light. The results describe that host on the days I scanned it. Port 21 was open on 4 December but not on 2 December, so the findings are a snapshot and not a permanent description.
- **Scan options trade accuracy for speed.** To finish the ports 1–1000 scan I used `--max-retries 1` and `--host-timeout`. On a lossy or filtered network these settings could cause Nmap to miss an open port.
- **Unreliable OS guesses.** Nmap's OS detection returned no exact match for `scanme.nmap.org` (it reported VirtualBox, Slirp and AT&T guesses). My VM sits behind NAT, so the traceroute and fingerprint do not show the real network path. TTL fingerprinting in Question 4 is also only a hint, since TTL drops at every hop and can be changed.
- **Lab C was offline.** The packet captures, the Nmap result and the Nessus export were provided files. The Question 3 findings are interpreted from version banners and known CVEs and were not tested against a real host. Nothing was exploited.
- **Nessus results were imported, not scanned.** I only analysed the imported scan (one host, authentication failed). I did not run my own Nessus scan, and I did not run the Ghostcat exploit. "Exploit available" in Nessus means an exploit exists, not that I verified it against the host.
- **Flag decoding depends on outside tools.** The second flag required opening a Google Doc and using the dCode online decoder. The spaces in "EX MACHINA AVA" were added by me, because the decoder returns the letters without spaces.

---

## 8. References

- Nmap Project. *Nmap Reference Guide.* https://nmap.org/book/man.html
- Nmap Project. *Port Scanning Techniques.* https://nmap.org/book/man-port-scanning-techniques.html
- Nmap Project. *OS Detection.* https://nmap.org/book/man-os-detection.html
- Nmap Project. *scanme.nmap.org* (authorised practice target). http://scanme.nmap.org/
- Rapid7. *Metasploit Documentation.* https://docs.metasploit.com/
- Wireshark Foundation. *Wireshark Documentation.* https://www.wireshark.org/docs/
- Wireshark Foundation. *tshark manual page.* https://www.wireshark.org/docs/man-pages/tshark.html
- dCode. *Tic-Tac-Toe Cipher.* https://www.dcode.fr/tic-tac-toe-cipher
- Tenable. *Nessus plugin 134862: Apache Tomcat AJP Connector Request Injection (Ghostcat).* https://www.tenable.com/plugins/nessus/134862
- NIST NVD. *CVE-2020-1938 (Ghostcat).* https://nvd.nist.gov/vuln/detail/CVE-2020-1938
- NIST NVD. *CVE-2017-0144 (EternalBlue).* https://nvd.nist.gov/vuln/detail/CVE-2017-0144
- NIST NVD. *CVE-2011-2523 (vsftpd 2.3.4 backdoor).* https://nvd.nist.gov/vuln/detail/CVE-2011-2523
- NIST NVD. *CVE-2011-3192 (Apache Range header denial of service).* https://nvd.nist.gov/vuln/detail/CVE-2011-3192
- NIST NVD. *CVE-2015-5600 (OpenSSH keyboard-interactive).* https://nvd.nist.gov/vuln/detail/CVE-2015-5600
- Microsoft. *Security Bulletin MS17-010.* https://learn.microsoft.com/en-us/security-updates/security-bulletins/2017/ms17-010
- IETF. *RFC 791 – Internet Protocol (TTL field).* https://www.rfc-editor.org/rfc/rfc791
- IETF. *RFC 959 – File Transfer Protocol.* https://www.rfc-editor.org/rfc/rfc959
