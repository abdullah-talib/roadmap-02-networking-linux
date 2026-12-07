# Stage 2: Networking, Linux and Scripting

Part of the [Blue Team Roadmap](https://github.com/abdullah-talib/blue-team-roadmap). Previous: [Foundations](https://github.com/abdullah-talib/roadmap-01-foundations) · Next: [SOC and SIEM](https://github.com/abdullah-talib/roadmap-03-soc-siem)

**Goal:** read network traffic and logs comfortably, work fast on the Linux command line, and automate small tasks with Python. Every later stage depends on this.

**Time:** 6 to 8 weeks at about 10 hours a week.

## What to learn

### Networking
- [ ] OSI and TCP/IP models, and why the layers matter for detection
- [ ] IP addressing, subnetting, NAT, ports and protocols
- [ ] TCP handshake, UDP, ICMP
- [ ] DNS, HTTP/HTTPS, TLS, SMTP, SMB, RDP, SSH
- [ ] Firewalls, proxies, VPNs, IDS/IPS
- [ ] Reading packet captures in Wireshark and on the command line with `tcpdump`

### Linux
- [ ] File system layout, permissions, users and groups
- [ ] Processes, services (`systemd`), scheduled tasks (`cron`)
- [ ] Logs: `/var/log`, `journalctl`, authentication logs
- [ ] Text processing: `grep`, `awk`, `sed`, `cut`, `sort`, `uniq`
- [ ] Networking commands: `ip`, `ss`, `dig`, `curl`

### Scripting
- [ ] Bash scripts with variables, loops and conditions
- [ ] Python: files, regular expressions, JSON and CSV, `requests`
- [ ] PowerShell basics (many German SOCs are Windows and Microsoft heavy)

## Free resources

| Resource | Type | Why |
|---|---|---|
| [Professor Messer: CompTIA Network+](https://www.professormesser.com) | Video course | Solid networking foundation for free |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | Wargame | The classic way to learn the Linux command line |
| [Wireshark documentation and sample captures](https://www.wireshark.org) | Docs and data | Learn the tool every analyst uses |
| [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net) | Exercises | Real malicious traffic with questions and answers |
| [Automate the Boring Stuff with Python](https://automatetheboringstuff.com) | Free book | Practical Python for beginners |
| [TryHackMe](https://tryhackme.com) | Labs | Networking and Linux fundamentals rooms |

## Hands-on labs

1. Finish OverTheWire Bandit up to level 20.
2. Capture your own traffic while visiting a website and identify the DNS query, the TCP handshake and the TLS handshake in Wireshark.
3. Solve two exercises from Malware-Traffic-Analysis.net and write down the infected host, the malicious domain and the indicators of compromise.
4. Write a Python script that reads an SSH authentication log and prints the IP addresses with the most failed logins.

## Portfolio project

Build a small **log parser** in Python: input a Linux `auth.log` or an Apache access log, output a summary of failed logins, top source IPs and suspicious user agents as CSV and Markdown. Include sample logs and tests.

## Done when

- [ ] You can explain what happens on the network when you open a website
- [ ] You can find a suspicious connection in a packet capture without a step-by-step guide
- [ ] You can write a 50-line Python or Bash script without copying it

## License

[MIT](LICENSE)
