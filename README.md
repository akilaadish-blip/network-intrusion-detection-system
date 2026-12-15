# Network Intrusion Detection System (NIDS)

A network-based intrusion detection system built with **Suricata**, featuring custom detection rules, continuous traffic monitoring, an automated response mechanism, and a visual dashboard.

## Features
| Requirement | Implementation |
|---|---|
| Set up a network-based IDS | Suricata (`config/suricata-setup.md`) |
| Configure rules and alerts | 9 custom rules in `rules/local.rules` |
| Monitor traffic continuously | Suricata runs as a service, writing `eve.json` + `fast.log` |
| Response mechanisms | `scripts/auto_response.py` blocks attackers via iptables (auto-unblock) |
| Visualize attacks | `scripts/dashboard.py` generates charts and `report.html` |

## Detections
Ping/ICMP recon, SYN port scans, SSH brute force, SQL injection, directory traversal, XSS, sqlmap/Nikto scanners, Telnet use.

## Architecture
```
Network traffic -> Suricata (rules) -> eve.json / fast.log
                                         |-> auto_response.py -> iptables DROP (temporary block)
                                         |-> dashboard.py     -> PNG charts + report.html
```

## Setup (Ubuntu / Kali / Debian)
```bash
sudo apt update && sudo apt install -y suricata python3-pip
sudo suricata-update                         # download ET Open rules
sudo cp rules/local.rules /etc/suricata/rules/local.rules
# then follow config/suricata-setup.md and restart Suricata
pip3 install -r requirements.txt
```

## Usage
```bash
# 1. Watch live alerts
sudo tail -f /var/log/suricata/fast.log

# 2. Generate test attacks (from another VM, against YOUR lab machine only)
./scripts/simulate_attacks.sh <target-ip>

# 3. Automated response (dry run first, then --enforce)
sudo python3 scripts/auto_response.py
sudo python3 scripts/auto_response.py --enforce --block-time 300

# 4. Dashboard
python3 scripts/dashboard.py --eve /var/log/suricata/eve.json
# demo without Suricata:
python3 scripts/generate_sample_data.py && python3 scripts/dashboard.py
```

## Screenshots
Add your own screenshots to `docs/` (Suricata running, fast.log alerts, blocked IP, dashboard) and link them here:
```
![Alerts](docs/alerts.png)
![Dashboard](docs/dashboard.png)
```

## Disclaimer
For educational use in an isolated lab. Only test against systems you own or have permission to test.

## Author
**Akil Aadish A** - B.Tech CSE (Cybersecurity), SRM Institute of Science and Technology, Ramapuram
