# Lab 6: Scanning (Nmap, Metasploit & File Analysis)

**Name:** NUR AUNI NAJIHA BINTI MOHD ZAMRI  
**Class:** L01_B04  
**Course:** IKB21004 / IKB21403 – Vulnerability Analysis  

> **Scope & Authorisation:** Active scans in Lab A and Lab B were performed only on my local Kali environment (`localhost` / `10.0.2.15`) and `scanme.nmap.org` (`45.33.32.156`), which is provided for authorized Nmap practice scans. Lab C was analysed using the lab files provided on VLE (`Network_Scan.nessus`, `packet1.pcap`, `packet2.pcap`, and `TASK W6 W7.pdf`).

---

## Lab A: Nmap Port Scanning

### 1. Updating Kali & Starting the Local HTTP Server (Steps 1–7)
I opened the terminal in Kali, refreshed the package list with `sudo apt update`, created the `lab` and `http-server` directories, wrote a simple `index.html` page, and started Python's HTTP server on port `8000`.

```bash
sudo apt update
mkdir lab
cd lab
mkdir http-server
cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
