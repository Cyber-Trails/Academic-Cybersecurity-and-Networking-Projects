# Fundamentals of IT and Networking

> Academic project · NETW 191 · DeVry University, B.S. Cybersecurity and Networking · October 2022

![Title slide](images/slide-01.webp)

## Overview

Building and securing a small office network in virtual labs: an IPv4 addressing scheme for a SOHO router, connectivity testing between two computers, a Class C network split into subnets, and the router settings that protect a wireless network.

## Key facts

| | | |
|---|---|---|
| Default gateway | **192.168.1.1** | Found with ip route |
| Subnets | **2 × /25** | From one Class C block |
| Usable hosts | **126** | In each /25 subnet |
| Slides | **29** | Full presentation |

## A network strong enough for the IoT

For devices to exchange data over the internet and turn a flood of sensor data into insight in real time, the network underneath has to be strong.

## One block, two networks

Two loopback interfaces on the SOHO router, each given an address from a new /25 subnet, then reached from Computer 1.

| | | |
|---|---|---|
| Subnet 1 · network | **192.168.5.0** | Hosts .1 to .126 · broadcast .127 |
| Subnet 2 · network | **192.168.5.128** | Hosts .129 to .254 · broadcast .255 |
| Mask | **/25** | 255.255.255.128 |

## Closing the easy doors

**Change the default login**  
The factory username and password are admin and admin, published online. Whoever has them gets administrator access to every device on the network.

**Static or dynamic addresses**  
On a small network, static IP addresses give more control: each device is assigned by hand, so the administrator can monitor them all.

**MAC filtering**  
Allow and deny rules decide which wireless stations may reach the access point. With "allow" enabled and an empty list, no station can connect.

**Encrypt the wireless**  
The vendor strongly recommends WPA2-PSK with AES, whose longer keys of 128, 192 or 256 bits make it far harder to break.

> Subnetting was challenging for me at first. I watched countless videos online and attended two huddles. I did so much research, and finally I am able to understand how to divide subnets.

## Skills from the project

**Networks**  
- Network reference models
- IP addressing conventions
- Subnets and VLANs
- Protocols and routing

**Infrastructure**  
- Transmission media
- WAN technologies
- Security devices and controls
- Producing a network to a specification

**Soft skills**  
- Problem solving
- Attention to detail
- Patience in computational learning

## Takeaway

After this course I decided to pursue a bachelor's degree in Information Technology and Networking, specializing in cybersecurity.

## Evidence

- Full presentation (PDF): [NETW191-IT-and-Networking-Presentation.pdf](NETW191-IT-and-Networking-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-netw191.html

![Slide 10](images/slide-10.webp)

![Slide 14](images/slide-14.webp)

![Slide 19](images/slide-19.webp)

![Slide 22](images/slide-22.webp)

![Slide 27](images/slide-27.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

Back to the [index of academic projects](../README.md).
