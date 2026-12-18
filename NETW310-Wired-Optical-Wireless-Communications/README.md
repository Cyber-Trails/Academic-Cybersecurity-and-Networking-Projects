# Wired, Optical and Wireless Communications

> Academic project · NETW 310 · DeVry University, B.S. Cybersecurity and Networking · February 2024

![Title slide](images/slide-01.webp)

## Overview

How data really travels: AM signals worked out by equation and seen on a spectrum analyzer, digital sampling and line codes, the rules of structured cabling, antenna gain, free-space path loss and bit errors over fading channels, analysed in MATLAB.

## Key facts

| | | |
|---|---|---|
| Carrier | **100 kHz** | Modulated by a 10 kHz signal |
| Path loss | **66.07 dB** | Over 20 m at 2.4 GHz |
| Distance doubled | **+6 dB** | Path loss, confirmed by calculation |
| Slides | **29** | Full presentation |

## From a signal to a link

## What the numbers showed

**Sampling**  
More samples per second represent a signal more accurately but raise the data rate. Sample at least twice the highest frequency, the Nyquist rule, or the signal distorts.

**Line codes**  
Manchester encoding changes voltage in the middle of every bit, doubling the signalling rate, so it needs more bandwidth than unipolar NRZ.

**Twisted pair**  
The twists cancel crosstalk between wires. Keep UTP cable 8 to 12 inches from 110-volt power lines.

**Antennas**  
For the same dish, lower frequencies focus better; for the same frequency, a larger dish gives higher gain.

| | | |
|---|---|---|
| 20 metres | **66.07 dB** | Free-space path loss at 2.4 GHz |
| 40 metres | **72.09 dB** | About 6 dB more |
| 80 metres | **78.11 dB** | About 6 dB more again |

> At a 10 dB signal-to-noise ratio, about 3 in 100 bits arrive in error on the Rician channel, against 3 in a million on the AWGN channel: a factor of 10,000.

## Skills from the project

**Analysis**  
- MATLAB through Citrix
- A virtual oscilloscope and spectrum analyzer
- Graphing radio frequencies in Desmos

**Transmission**  
- Analog and digital transmission
- Transmission lines and optical links
- Wave propagation in wireless

**Troubleshooting**  
- Testing equipment
- Sources of interference
- Reducing electromagnetic interference

## Takeaway

Secure and efficient communication systems matter in an interconnected world, and this knowledge carries into addressing security concerns in communication systems.

## Evidence

- Full presentation (PDF): [NETW310-Communications-Lab-Presentation.pdf](NETW310-Communications-Lab-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-netw310.html

![Slide 06](images/slide-06.webp)

![Slide 09](images/slide-09.webp)

![Slide 15](images/slide-15.webp)

![Slide 22](images/slide-22.webp)

![Slide 25](images/slide-25.webp)

![Slide 28](images/slide-28.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

Slides 22 and 23 were corrected in December 2026: the free-space path loss values were recalculated from the formula shown on the slides.

Back to the [index of academic projects](../README.md).
