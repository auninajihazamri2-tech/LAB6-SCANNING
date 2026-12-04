## 2. Lab A: Nmap Port Scanning

### 2.1 Updating Kali & Starting the Local HTTP Server
I started by updating Kali's package list and setting up a local folder (`lab/http-server`) with an `index.html` file and a Python HTTP server listening on port `8000`.

| Step | Command | Purpose | Screenshot |
| :--- | :--- | :--- | :--- |
| Package list refresh | `sudo apt update` | Fetch latest package metadata from Kali repos | ![APT Update](images/labA-01.png) |
| Local web server | `mkdir -p lab/http-server && cd lab/http-server`<br>`echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html`<br>`python3 -m http.server 8000` | Host a test HTTP service on port `8000` | ![HTTP Server Setup](images/labA-02.png) |

**Interpretation:** `sudo apt update` pulled `77.7 MB` of package index data and reported `1285 packages can be upgraded`, keeping the environment current before scanning. The second screenshot shows `python3 -m http.server 8000` running on `0.0.0.0:8000`, giving me a local target port to test.

---

### 2.2 Scanning `localhost` Port `8000` (`-p`, `-sV`, `-v`, `-sT`)
From a second terminal, I scanned `localhost` (`127.0.0.1`) on port `8000` using different Nmap flags while watching the HTTP server logs for incoming traffic.

| Scan / View | Command / Output | What It Shows | Screenshot |
| :--- | :--- | :--- | :--- |
| Basic, Version & Verbose | `nmap -p 8000 localhost`<br>`nmap -sV -p 8000 localhost`<br>`nmap -v -p 8000 localhost` | Port `8000/tcp` is `open`; `-sV` identifies `SimpleHTTPServer 0.6 (Python 3.14.7)`; `-v` adds scan phase & packet counts | ![Nmap Basic, sV, and v](images/labA-03.png) |
| Verbose & TCP Connect | `nmap -v -p 8000 localhost`<br>`nmap -sT -p 8000 localhost` | Confirms `8000/tcp open http-alt` using a full TCP `connect()` handshake in `-sT` | ![Nmap Verbose and sT](images/labA-04.png) |
| HTTP Server Logs | `python3 -m http.server 8000` (server console) | Shows `GET`, `POST`, and Nmap probe requests hitting port `8000` (plus connection resets) | ![HTTP Server Logs](images/labA-05.png) |

**Interpretation:** Without `-sV`, Nmap guesses `http-alt` from the port number alone, whereas `-sV` probes the service and reveals `SimpleHTTPServer 0.6 (Python 3.14.7)`. Adding `-v` shows extra scan details like timing and packet counts (`1` sent, `2` received), `-sT` completes full TCP connections, and the server terminal confirms Nmap's HTTP/version probes reached port `8000`.

---

### 2.3 Scanning `scanme.nmap.org` & Checking `nmap --help`
Next, I scanned `scanme.nmap.org` (`45.33.32.156`) across ports `1-1000` and with `-A` (using `--max-retries 1` and `--host-timeout` to avoid slow retries on filtered ports), then reviewed `nmap --help`.

| Activity | Command | Key Output | Screenshot |
| :--- | :--- | :--- | :--- |
| Ports `1–1000` | `nmap -p 1-1000 --max-retries 1 --host-timeout 3m scanme.nmap.org` | `22/tcp` (`ssh`) and `80/tcp` (`http`) open; `656` closed, `342` filtered | ![Scanme 1-1000](images/labA-06.png) |
| Aggressive Scan (`-A`) | `nmap -A --max-retries 1 --host-timeout 4m scanme.nmap.org` | SSH host keys, `Apache httpd 2.4.7 ((Ubuntu))` on port `80`, `9929/tcp`, 1-hop traceroute, approximate OS guesses | ![Scanme -A](images/labA-07.png) |
| Help Reference (Part 1) | `nmap --help` | Target spec, host discovery, scan types, port options, version/script flags | ![Nmap Help 1](images/labA-08.png) |
| Help Reference (Part 2) | `nmap --help` | Timing/evasion, output formats (`-oN`, `-oX`, `-oG`, `-oA`), misc options, examples | ![Nmap Help 2](images/labA-09.png) |

**Interpretation:** Both `1-1000` and `-A` confirm ports `22` and `80` are open on `scanme.nmap.org`, with `-A` adding service versions (`Apache httpd 2.4.7 ((Ubuntu))`), SSH host keys, traceroute, and approximate OS guesses (noting that exact OS matches weren't conclusive under the test conditions). The `nmap --help` screenshots summarize the flags available for customizing scans and saving output.
```[cite: 7, 8, 9, 10, 11, 12, 13, 14, 15]

Send over your **Lab B** and **Lab C** screenshots next if you'd like them formatted in the exact same way!
