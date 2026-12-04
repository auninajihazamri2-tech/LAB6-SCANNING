# Lab 6: Scanning (Nmap, Metasploit & File Analysis)

**Name:** [YOUR FULL NAME] · **Class:** [YOUR CLASS] · **Course:** IKB21403 Vulnerability Analysis · **Deadline:** 4 December 2026

> **Scope and authorisation:** Active scans in Lab A and Lab B were run only on my own Kali machine (`localhost` / `10.0.2.15`) and `scanme.nmap.org` (`45.33.32.156`), which is provided for Nmap practice scans. Lab C was completed offline using the lab files provided on VLE (`Network_Scan.nessus`, `packet1.pcap`, and `packet2.pcap`). No unauthorised systems were scanned.

## Table of Contents

1. [Lab Environment](#1-lab-environment)
2. [Lab A: Nmap Port Scanning](#2-lab-a-nmap-port-scanning)
3. [Lab B: Metasploit Port Scanning](#3-lab-b-metasploit-port-scanning)
4. [Lab C: File Analysis (PCAP, Nmap, TTL & Nessus)](#4-lab-c-file-analysis-pcap-nmap-ttl--nessus)
5. [Summary & Key Takeaways](#5-summary--key-takeaways)

---

## 1. Lab Environment

| Item | Value |
| :--- | :--- |
| Attacker / analysis OS | Kali Linux (`kali@kali`) |
| Network interfaces | `lo` (`127.0.0.1/8`), `eth0` (`10.0.2.15/24`) |
| Tools used | Nmap, Metasploit Framework (`msfconsole`), `tshark`, Wireshark, `strings`, `xxd`, `base64`, dCode |
| Local test target | `localhost` / `10.0.2.15` on TCP port `8000` (Python `http.server`) |
| Practice external target | `scanme.nmap.org` (`45.33.32.156`) |
| Offline lab files | `Network_Scan.nessus`, `packet1.pcap`, `packet2.pcap` |

---

## 2. Lab A: Nmap Port Scanning

### 2.1 Updating Kali & Starting the Local HTTP Server (Steps 1–7)
Before running port scans, I refreshed Kali's package list, created a working directory (`lab/http-server`) with a simple `index.html` file, and started Python's built-in HTTP server on port `8000`.

```bash
sudo apt update
mkdir lab
cd lab
mkdir http-server
cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
StepWhat HappenedScreenshotPackage list updateRefreshed Kali repository metadata (77.7 MB fetched, 1285 packages can be upgraded)Local HTTP serverStarted python3 -m http.server 8000 listening on 0.0.0.0:8000What this means: Keeping the package index updated first avoids stale metadata, and running a local HTTP server on port 8000 gives me a safe service on my own machine to test Nmap against and watch incoming traffic.2.2 Scanning localhost Port 8000 (-p, -sV, -v, -sT) (Steps 8–9)From another terminal, I scanned port 8000 on localhost using a basic port scan, -sV, -v, and -sT, while checking the HTTP server terminal to see what requests arrived.Bashnmap -p 8000 localhost
nmap -sV -p 8000 localhost
nmap -v -p 8000 localhost
nmap -sT -p 8000 localhost
Scan / ViewWhat It ShowsScreenshot-p, -sV, and -v scansPort 8000/tcp is open; -sV identifies SimpleHTTPServer 0.6 (Python 3.14.7); -v adds scan details and packet counts-v and -sT scansConfirms 8000/tcp open http-alt and shows -sT completing a full TCP connectionHTTP server console logsShows GET, POST, and Nmap probe requests hitting port 8000 along with connection resetsWhat this means: A plain port scan (nmap -p 8000 localhost) only guesses http-alt from the port number, whereas -sV actively probes the service and reveals SimpleHTTPServer 0.6 (Python 3.14.7). Adding -v shows extra scan progress and raw packet counts, -sT completes full TCP handshakes, and the server terminal confirms Nmap's probes reached port 8000.2.3 Scanning scanme.nmap.org & Checking nmap --help (Step 12)Next, I scanned scanme.nmap.org (45.33.32.156) over ports 1-1000 and with -A (using --max-retries 1 and --host-timeout so filtered ports didn't slow things down too much), then checked nmap --help.Bashnmap -p 1-1000 --max-retries 1 --host-timeout 3m scanme.nmap.org
nmap -A --max-retries 1 --host-timeout 4m scanme.nmap.org
nmap --help
ActivityKey FindingsScreenshotPorts 1–1000 scanFound 22/tcp (ssh) and 80/tcp (http) open (656 closed, 342 filtered)Aggressive scan (-A)Showed SSH host keys, Apache httpd 2.4.7 ((Ubuntu)) on port 80, 9929/tcp, 1-hop traceroute, and approximate OS guessesnmap --help (Part 1)Displays target selection, host discovery, scan types, port options, and version/script flagsnmap --help (Part 2)Displays timing/evasion controls, output formats (-oN, -oX, -oG, -oA), and examplesWhat this means: Scanning scanme.nmap.org confirms ports 22 and 80 are open, while -A adds richer detail like Apache httpd 2.4.7 ((Ubuntu)), SSH host keys, traceroute, and approximate OS guesses (while noting that exact OS matches weren't conclusive under the test conditions). Reviewing nmap --help makes it easy to pick the right flags and output formats for different situations.3. Lab B: Metasploit Port Scanning3.1 Checking Network Interfaces & Launching msfconsoleI checked my Kali interfaces with ip a to see the local IP address (10.0.2.15) and loopback interface (lo), then started msfconsole and tested the SYN scanner.Baship a
sudo msfconsole
StepObservationScreenshotNetwork interface check (ip a)Shows lo (127.0.0.1/8) and eth0 (10.0.2.15/24) up and configuredSYN scan & msfconsole restartRuns auxiliary/scanner/portscan/syn (no open ports printed on that run) before restarting msfconsoleWhat this means: Checking ip a first makes it clear which IP address and interface (eth0 at 10.0.2.15) belong to the Kali machine before configuring Metasploit modules.3.2 Selecting portscan/tcp & Scanning 10.0.2.15:8000After restarting msfconsole, I listed the auxiliary/scanner/portscan modules (0–4), saw that run gives Unknown command: run before a module is active, and then selected use 3 (auxiliary/scanner/portscan/tcp) to scan 10.0.2.15 on port 8000.Bashuse auxiliary/scanner/portscan
use 3
set RHOST 10.0.2.15
set PORTS 8000
set THREADS 20
show options
run
StepObservationScreenshotPortscan module listing & prompt checkLists modules 0–4 (ftpbounce, xmas, ack, tcp, syn) and shows Unknown command: run when no module is selectedTCP portscan configuration & runSets RHOST 10.0.2.15, PORTS 8000, THREADS 20, checks show options, and reports [+] 10.0.2.15:8000 - TCP OPENAvailable portscan modulesShows the full list of auxiliary/scanner/portscan modules available in MetasploitWhat this means & comparison with Nmap: Both Nmap and Metasploit's portscan/tcp scanner confirm port 8000 is open on the local host. The main difference is depth and workflow: Nmap (especially with -sV or -A) gives service banners, versions, and detailed port states (open, closed, filtered), whereas Metasploit's port scanner focuses on reporting open ports inside the Metasploit framework.4. Lab C: File Analysis (PCAP, Nmap, TTL & Nessus)4.1 packet1.pcap Analysis & Flag ExtractionI opened ~/Downloads to verify the lab files (Network_Scan.nessus, packet1.pcap, packet2.pcap), inspected packet1.pcap in Wireshark and tshark, extracted printable strings, and decoded the hidden payload.Bashcd ~/Downloads
ls
wireshark packet1.pcap &
tshark -r packet1.pcap -Y icmp -T fields -e frame.number -e frame.len -e data.data
strings -n 6 packet1.pcap
echo "55315644564559794d44497a6532467058326c7a58324e7662327839" | xxd -r -p
echo "U1VDVEYyMDIze2FpX2lzX2Nvb2x9" | base64 -d
StepWhat Was FoundScreenshotLab files in ~/DownloadsConfirms Network_Scan.nessus, packet1.pcap, and packet2.pcap are presentpacket1.pcap in WiresharkShows ICMP echo requests and replies between 172.24.20.31 and 171.64.20.62Launching Wireshark from CLIStarts Wireshark on packet1.pcap in the backgroundtshark ICMP packets 1–22Shows repeating 98-byte ICMP frames with identical hex payload (101112...3637)tshark ICMP packet 37Packet 37 stands out with length 70 and hex data 55315644564559794d44497a6532467058326c7a58324e7662327839strings -n 6 packet1.pcapSurfaces the Base64-like string U1VDVEYyMDIze2FpX2lzX2Nvb2x9Hex & Base64 decodingxxd -r -p turns the hex into U1VDVEYyMDIze2FpX2lzX2Nvb2x9, and base64 -d decodes the flagFlag 1: SUCTF2023{ai_is_cool}. Because the payload was sent in plaintext/unencrypted packet data rather than strong encryption, it could be recovered directly once spotted.4.2 packet2.pcap Analysis, Link Extraction & Cipher DecodingNext, I inspected packet2.pcap using tshark stream-following and Wireshark (ftp filter and tcp.stream eq 1), opened the extracted URL in the "Club Tux" Google Doc, and decoded the symbols with dCode's Tic-Tac-Toe cipher tool.Bashtshark -r packet2.pcap -q -z follow,tcp,ascii,0
tshark -r packet2.pcap -q -z follow,tcp,ascii,2
wireshark packet2.pcap &
StepWhat Was FoundScreenshottshark TCP streams 0 & 2Stream 2 contains the URL https://tinyurl.com/yr5zprz4packet2.pcap in WiresharkOpens the capture showing ICMP followed by TCP trafficTCP stream 1 (tcp.stream eq 1)Shows an FTP session transferring global_thermonuclear_war.gamerules.txt in passive modeWireshark ftp filterShows USER anonymous, PASS, 230 Login OK, and RETR global_thermonuclear_war.gamerules.txt"Club Tux" Google DocDisplays 12 Tic-Tac-Toe / grid symbolsdCode Tic-Tac-Toe decoderDecodes the symbols to EXMACHINAAVA (EX MACHINA AVA)Flag 2: SUCTF2023{EX MACHINA AVA} (from EXMACHINAAVA decoded from the 12 symbols in the document linked from packet2.pcap).4.3 Nmap Output Interpretation, TTL Hints & Nessus (Ghostcat)Nmap service interpretation: Outdated or exposed services on ports like 21/tcp (ftp), 22/tcp (ssh), 80/tcp (http), 139/tcp (netbios-ssn), and 445/tcp (microsoft-ds / SMB) create clear attack surface—especially unpatched SMB (MS17-010 / EternalBlue) or outdated/backdoored daemons—so patching vulnerable software, closing unnecessary ports, and restricting exposed services are essential.OS fingerprinting via TTL: Initial TTL values give a rough clue (64 for Linux/Unix, 128 for Windows, 255 for network devices), though TTL drops by 1 per router hop and can be modified, so it should be treated as an estimate rather than proof.Nessus finding (Network_Scan.nessus – Ghostcat): Apache Tomcat AJP Connector Request Injection (CVE-2020-1938 / Plugin ID 134862) affects the AJP service (ajp13, commonly on TCP port 8009) with a high CVSS score (9.8 on CVSS v3.0) and known public exploits; upgrading Tomcat to a patched release and disabling or securing the AJP connector resolves the issue.5. Summary & Key TakeawaysReconnaissance depth matters: Basic port scans only show whether a port is open or closed, while version/service scans (-sV, -A) reveal actual software and versions.Different tools fit different tasks: Nmap is great for fast network and service discovery, Metasploit integrates scanning with exploitation workflows, and Wireshark/tshark + Nessus help uncover hidden data and prioritised vulnerabilities in files and scan results.Plaintext & unpatched services are risky: Unencrypted transfers leak sensitive data easily, and unpatched/exposed services create straightforward entry points if left unhardened.Code snippet
