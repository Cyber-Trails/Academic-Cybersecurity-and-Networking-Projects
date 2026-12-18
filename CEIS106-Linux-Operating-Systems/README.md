# Introduction to Operating Systems: Linux

> Academic project · CEIS 106 · DeVry University, B.S. Cybersecurity and Networking · June 2022

![Title slide](images/slide-01.webp)

## Overview

Produce a virtual machine with an operating system for the Internet of Things. Six modules of hands-on Linux inside a virtual machine: the file system, shell scripts, users and groups, network configuration and system monitoring.

## Key facts

| | | |
|---|---|---|
| Modules | **6** | From the file system to monitoring |
| Environments | **2** | Oracle VirtualBox and Azure Labs |
| DHCP messages traced | **4** | Discover, offer, request, acknowledge |
| Slides | **28** | Full presentation |

## The kernel behind the revolution

Behind every wave of new technology is an open-source kernel that has been creating wonders for years. This project learned it inside a virtualized environment, the foundation for virtualization and cloud computing.

## What the commands revealed

**Relative and absolute paths**  
An absolute path starts at the root, /. A relative path starts from the current directory and never begins with /.

**Script permissions**  
Read and write for the owner and the group, read only for everyone else, and no execute until the permissions were changed.

**A DHCP conversation**  
Releasing and renewing the address showed the four DHCP messages: DHCPDISCOVER, DHCPOFFER, DHCPREQUEST and DHCPACK.

**Who really ran it**  
Process accounting showed root, not the student account: sudo means "superuser do", so the superuser ran the command.

> Linux is case sensitive, and during the hands-on labs I had some errors due to misspelled words or a missed letter. It was a challenge to be extra cautious and precise.

## When the virtual machine failed

**The failure**  
After module 5, Ubuntu on VirtualBox stopped launching and stayed blank. A repair would most likely have overwritten the files.

**The fix**  
A fresh start on Azure Labs and all six modules completed again: tedious, but every command was reviewed a second time.

## Skills from the project

**Systems**  
- Virtual machines in Azure Labs and VirtualBox
- Key features of the Linux OS
- The Linux file system

**Administration**  
- Shell scripts and file permissions
- Users and groups in the CLI
- Network configuration and utilities

**Security**  
- Monitoring processes and user activity
- Watching network bandwidth
- Identifying and mitigating security risks

## Takeaway

Linux can be intimidating. With practice and diligence it becomes a skill to offer, and it stays part of the goal on the path to cybersecurity engineering.

## Evidence

- Full presentation (PDF): [CEIS106-Linux-Operating-Systems-Presentation.pdf](CEIS106-Linux-Operating-Systems-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-linux.html

![Slide 10](images/slide-10.webp)

![Slide 19](images/slide-19.webp)

![Slide 21](images/slide-21.webp)

![Slide 24](images/slide-24.webp)

![Slide 26](images/slide-26.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

Back to the [index of academic projects](../README.md).
