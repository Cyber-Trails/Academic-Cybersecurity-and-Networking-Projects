# Virtualization and Cloud Computing with Microsoft Azure

> Academic project · NETW 211 · DeVry University, B.S. Cybersecurity and Networking · December 2022

![Title slide](images/slide-01.webp)

## Overview

Five hands-on builds in Microsoft Azure: a virtual machine, a virtual network with two subnets, a secured SSH connection, blob storage and automated monitoring with alerts.

## Key facts

| | | |
|---|---|---|
| Builds | **5** | From compute to monitoring |
| Usable addresses | **251** | Of 254 in each Azure /24 subnet |
| Virtual machines | **2** | One in each subnet |
| Slides | **34** | Full presentation |

## From one VM to a monitored cloud

Cloud computing puts storage, compute and software on demand, reachable from anywhere with a browser. The course explored it build by build.

## Where did the missing addresses go?

> A /24 network has 254 usable addresses, yet each Azure subnet showed 251. Azure reserves the network address, the default gateway, two addresses that map Azure DNS into the VNet, and the broadcast address.

**Hot tier**  
For data that is used often and must be available immediately.

**Cool tier**  
For data accessed less often and kept for 30 days or more, at lower storage cost.

**Archive tier**  
For data rarely or never accessed but kept for history: stored 180 days or more, not available immediately.

## What got in the way

**SSH on a Mac**  
The guide gave no Mac steps, so the build was finished on Windows and the Mac SSH process worked out afterwards. Now it works on both.

**A different interface**  
The video guide used an older Azure. Three rebuilds later, the written guide matched the current version step by step.

**Missing resource provider**  
Registering the Microsoft Insights provider on the subscription page unblocked the monitoring build.

## Takeaway

In cybersecurity, the cloud plays an important role in every aspect of security.

## Evidence

- Full presentation (PDF): [NETW211-Azure-Cloud-Computing-Presentation.pdf](NETW211-Azure-Cloud-Computing-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-cloud.html

![Slide 10](images/slide-10.webp)

![Slide 14](images/slide-14.webp)

![Slide 19](images/slide-19.webp)

![Slide 29](images/slide-29.webp)

![Slide 31](images/slide-31.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

Back to the [index of academic projects](../README.md).
