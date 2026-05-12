# Basic Network Sniffer using Python

## Overview

This project is a simple network packet sniffer developed using Python and the Scapy library. It captures live network packets and displays packet summaries in real time.

The project helps in understanding:

- Packet sniffing
- Network traffic monitoring
- Packet structures
- Basic networking concepts
- Real-time packet analysis

---

## Features

- Capture live network packets
- Display packet summaries in real time
- Analyze basic network traffic
- Understand TCP/IP communication
- Beginner-friendly cybersecurity project

---

## Technologies Used

- Python
- Scapy

---

## Installation

Install the required package using:

```bash
pip install scapy
```

---

## Run the Program

Execute the following command in the terminal:

```bash
python sniffer.py
```

---

## Source Code

```python
from scapy.all import sniff

def packet_callback(packet):
    print(packet.summary())

print("Starting Packet Sniffer...")

sniff(prn=packet_callback, count=5)
```

---

## Example Output

```text
Starting Packet Sniffer...

Ether / IP / TCP 54.178.114.7:https > 192.168.29.37:54190 A

Ether / IP / TCP 54.178.114.7:https > 192.168.29.37:54190 A / Raw

Ether / IP / TCP 192.168.29.37:54190 > 54.178.114.7:https A
```

---

## Output Explanation

- `IP` indicates IPv4 packets
- `TCP` indicates Transmission Control Protocol traffic
- `https` represents secure communication over port 443
- `Raw` indicates packets containing payload data

---

## Applications

- Network traffic analysis
- Cybersecurity learning
- Packet monitoring
- Educational demonstrations
- Basic protocol analysis

---

## Future Enhancements

- Protocol filtering
- GUI dashboard
- Packet statistics
- Traffic visualization
- Intrusion detection features
- CSV logging system

---

## Educational Purpose

This project is developed strictly for educational and authorized network analysis purposes.
---

## Project Screenshot

![Network Sniffer Output](output.png)