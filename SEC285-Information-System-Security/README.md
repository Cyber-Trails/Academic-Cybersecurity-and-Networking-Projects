# Information System Security

> Academic project · SEC 285 · DeVry University, B.S. Cybersecurity and Networking · February 2023

![Title slide](images/slide-01.webp)

## Overview

Principles of information security tested in live virtual labs: encrypting and shredding files, hardening a Linux server with a firewall, adding multifactor authentication, scanning for vulnerabilities, and writing a Bring Your Own Device (BYOD) security policy for personal devices at work, an exercise in IT governance.

## Key facts

| | | |
|---|---|---|
| Protects | **C · I · A** | Confidentiality, integrity, availability |
| Scanning tools | **3** | Nmap, Wireshark, Netcat |
| Default firewall policy | **DROP** | Every unmatched packet refused |
| Slides | **27** | Full presentation |

## Prevent the loss of confidentiality, integrity and availability

Data breaches, fraud and cyberattacks grow more common as we rely more on technology. Each lab put one defence into practice.

**Encryption**  
Data at rest encrypted with GNU Privacy Guard using a passphrase, then decrypted again, with a new public and private key pair generated.

**Secure deletion**  
Files destroyed with shred: overwritten several times, finished with zeros, then truncated and removed.

**A firewall**  
A stateless iptables firewall hardened the Linux server: with the default INPUT policy set to DROP, any incoming packet that matches no rule is dropped.

**Multifactor authentication**  
A verification code required at login, configured in the common-auth file.

**Vulnerability assessment**  
The server scanned with Nmap from Kali, traffic read with Wireshark, SSH connections checked with Netcat.

**A BYOD policy**  
Technical and administrative controls for employees who bring their own devices to work, written up as a full security policy (see IT governance below).

> With progress comes danger, unfortunately. However, it also leads to growth, explorations and innovations.

## Writing the BYOD security policy

A policy turns security goals into rules people can follow. This part of the project was writing one: the controls and guidelines for personal devices that reach company network resources. It was written for a fictional organization, ABC Corporation, starting from a free-use policy template that was updated and restructured into a new format.

| | | |
|---|---|---|
| Password length | **12+** | Upper and lower case, numbers and symbols |
| Password change | **90 days** | No reuse of the last ten |
| Idle lock | **5 min** | Password or PIN to unlock |

**Purpose and scope**  
Protects the confidentiality, integrity and availability of company data on personal devices. It covers employees, contractors, board members and volunteers, who must agree in writing before connecting a device.

**Threats it answers**  
- Data corruption and data loss
- Phishing and social engineering
- Malware and ransomware
- Network attacks and insider threats

**Devices and use**  
Laptops, tablets and phones may join the program after IT installs and configures the security software. It sets acceptable use, an approved app list, and apps only from official stores.

**Device security**  
- Strong passwords, idle lock, lockout after five failed logins
- No rooted or jailbroken devices
- Remote wipe of company data
- Containers that keep business and personal data apart

**Assessment and audits**  
Before approval a device is checked for disk encryption, antivirus, a clean malware scan, a firewall, a VPN and current patches. The InfoSec team then audits regularly and investigates any compromised device.

**Standards behind it**  
- NIST SP 800-46 on BYOD and remote access
- NIST SP 800-124 and SP 800-163 on mobile devices and apps
- Sarbanes-Oxley and GDPR

## What got in the way

**A trapped cursor**  
The mouse stuck outside the virtual machine; resizing windows and changing resolution failed. Capturing and releasing keyboard and mouse with Ctrl+Alt+Left fixed it.

**An outdated guide**  
The video guide was built on a different platform, so the written guide was followed side by side with it.

**Lab time-outs**  
The lab timed out early, so the project was repeated until the commands were familiar and finished sooner.

## Skills from the project

**Threats**  
- Types of malware
- Social engineering attacks
- The Caesar cipher

**Defence**  
- Encryption, decryption and shredding with GPG
- Hardening a server with iptables
- Multifactor authentication

**Assessment**  
- Network security analysis
- Vulnerability scanning
- Writing a BYOD security policy
- IT governance and compliance with NIST, GDPR and Sarbanes-Oxley

## Takeaway

SEC 285 ignited the fire to press on and pursue security: to help limit the risk of a breach, defend against threats, and recognize and respond to attacks.

## Evidence

- Full presentation (PDF): [SEC285-Information-System-Security-Presentation.pdf](SEC285-Information-System-Security-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-sec285.html

![Slide 08](images/slide-08.webp)

![Slide 13](images/slide-13.webp)

![Slide 15](images/slide-15.webp)

![Slide 23](images/slide-23.webp)

![Slide 24](images/slide-24.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

Back to the [index of academic projects](../README.md).
