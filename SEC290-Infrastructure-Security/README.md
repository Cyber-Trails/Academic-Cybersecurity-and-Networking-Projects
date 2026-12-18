# Fundamentals of Infrastructure Security

> Academic project · SEC 290 · DeVry University, B.S. Cybersecurity and Networking · April 2023

![Title slide](images/slide-01.webp)

## Overview

Safeguarding infrastructure with real security tools: firewall rules, Snort sensors for intrusion detection, SSL encryption, packet analysis to catch attacks hidden in network traffic, exploiting Microsoft vulnerabilities and live memory analysis.

## Key facts

| | | |
|---|---|---|
| Malicious host | **.25.200** | Identified from packet evidence |
| Target host | **.25.1** | On the 192.168.25.0 network |
| Attack found | **FIN flood** | A denial-of-service pattern |
| Slides | **35** | Full presentation |

## Reading the story behind the packets

A Wireshark capture, read packet by packet: what each flag, port and time-to-live value says about who is talking and why.

**Port 23, Telnet**  
Unencrypted: user names and passwords travel in clear text, and Trojans are known to use this port.

**Port 1723, PPTP**  
No longer considered secure: easily brute-forced, open to man-in-the-middle and bit-flipping attacks.

**Suspicious flags**  
URG, PSH and FIN set together push a packet to the front and then close the connection, and the target resets it.

**A FIN flood**  
A denial-of-service attack meant to consume computing power and saturate bandwidth, usually spoofed.

> Target host: 192.168.25.1. Malicious host: 192.168.25.200.

## Defences put into practice

**Firewall rules**  
Configured with iptables.

**Intrusion detection**  
Snort sensors deployed to recognise network intrusions.

**Encryption**  
An SSL/TLS file created and tested.

**Exploitation**  
Microsoft vulnerabilities exploited in the lab to understand them.

**Memory forensics**  
Live memory analysis of a running system.

**Tools**  
Snort, Security Onion, Nmap, Meterpreter and Wireshark.

## A four-day Wireshark marathon

**The challenge**  
Interpreting the packets accurately took more networking than the course had covered.

**The response**  
Four days of short courses, videos and every resource available, late into the night, until the capture made sense. It awakened a lasting interest in Wireshark.

## Takeaway

These skills protect not only the information infrastructure of businesses but also one's own perimeter of devices and data.

## Evidence

- Full presentation (PDF): [SEC290-Infrastructure-Security-Presentation.pdf](SEC290-Infrastructure-Security-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-sec290.html

![Slide 10](images/slide-10.webp)

![Slide 15](images/slide-15.webp)

![Slide 18](images/slide-18.webp)

![Slide 21](images/slide-21.webp)

![Slide 32](images/slide-32.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

The lab exercises ran in an isolated virtual network. This write-up stays at the level of what was observed and learned and does not include exploit instructions.

Back to the [index of academic projects](../README.md).
