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
use
