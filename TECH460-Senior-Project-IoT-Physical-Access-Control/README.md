# Secure, Scalable Management of IoT-Enabled Physical Access Control

> Academic project · TECH 460 · DeVry University, B.S. Cybersecurity and Networking · October 2026

![Title slide](images/slide-01.webp)

## Overview

How M.C. Dean can enhance the management of IoT-enabled physical access control systems through a secure, scalable, and interoperable architecture.

## Key facts

| | | |
|---|---|---|
| Weighted score | **92/100** | IoT-first open architecture, against 72/100 for traditional enterprise PACS |
| Implementation plan | **20 weeks** | design, procurement, pilot, validation, deployment, transition |
| Focus areas | **4** | administration, lifecycle, scalability, visibility |

## The problem

Mission-critical facilities that use network-connected physical security systems need a scalable and interoperable way to centrally manage access-control devices, credentials, configurations, and access activity while maintaining cybersecurity, reliability, and operational visibility.

## Four focus areas

- **Interoperability and centralized management.** Growing numbers of network-connected readers, controllers, biometric devices and cameras increase integration and administrative complexity as sites and endpoints scale.
- **Device and credential lifecycle.** Network-connected access-control devices and credentials require consistent provisioning, configuration, updating and maintenance across the environment.
- **Scalability and operational reliability.** Mission-critical facilities require dependable access-control operations even as sites, endpoints and connectivity dependencies expand.
- **Visibility and administration.** Central visibility into device status, configurations, credentials and access activity simplifies administration across connected sites.

## Options compared

- **Centralized enterprise PACS** (Alternative 1): Readers and door controllers connected to a central PACS server and database. Mature, with strong local control and robust offline options. Score: 72/100.
- **IoT-first open architecture** (Alternative 2, recommended): Network-connected controllers and gateways with open-standard device communications, unified through centralized management, with less proprietary lock-in. Score: 92/100.

### Weighted decision matrix

| Criterion | Weight | Traditional PACS (1-5) | IoT-first open architecture (1-5) |
|---|---|---|---|
| Interoperability | 20 | 3 | 5 |
| Scalability | 15 | 3 | 5 |
| Centralized administration | 15 | 4 | 5 |
| Cybersecurity | 15 | 4 | 4 |
| Reliability / continuity | 15 | 5 | 4 |
| Lifecycle / maintenance | 10 | 3 | 5 |
| Implementation / cost fit | 10 | 3 | 4 |

Each score is the weight times the rating, summed over the seven criteria: 72 and 92.

## Conceptual architecture

Credential / User → Reader / Door → Access Controller → Protected Network → Central Management

Conceptual project architecture, not a claim about M.C. Dean’s internal deployed topology. Sources: M.C. Dean (2026 ISC West); NIST SP 1800-2B; SIA OSDP.

## Implementation plan (20 weeks)

1. Requirements & site assessment
2. Design
3. Selection & procurement
4. Platform & network preparation
5. Pilot installation & integration
6. Validation & acceptance

## Validation and continuous improvement

Validation: Requirement → Test → Expected result → Pass / fail → Remediate and retest.

Improvement cycle: Monitor → Evaluate → Prioritize → Improve → Revalidate → Document.

## Legal, ethical and human factors

**Legal / compliance**  
- Protect credential, identity and access-event information under privacy, security and retention requirements.
- If biometrics are used, meet biometric privacy, consent and retention requirements.
- Define vendor responsibilities for updates, vulnerability response and lifecycle.

**Ethical**  
- Collect and retain only what legitimate physical-security purposes need.
- Restrict access to credential and event data; prevent secondary use.
- Keep human review where access data could affect decisions about a person.

**Cultural / human**  
- Recognize differing attitudes toward surveillance, privacy and biometrics.
- Clearly communicate what is collected, why, and how it is protected.
- Offer accessible alternative authentication where needed.

## Skills

- Cybersecurity and system design
- Technology evaluation with a weighted decision matrix
- Project management: WBS, schedule, validation, continuous improvement
- Professional communication and peer feedback

## Takeaway

Effective physical security modernization requires more than connected devices. It requires secure architecture, disciplined implementation, and continuous oversight.

## Evidence

- Full presentation (PDF): [TECH460-Senior-Project-Final-Presentation.pdf](TECH460-Senior-Project-Final-Presentation.pdf)
- Project page with all slides: https://cybertrails.tech/project-tech460.html

![Slide 12](images/slide-12.webp)

![Slide 14](images/slide-14.webp)

![Slide 18](images/slide-18.webp)

![Slide 21](images/slide-21.webp)

![Slide 23](images/slide-23.webp)

## Authorship and scope

This is coursework done in university labs and virtual environments, written up as a presentation. It shows what I learned and practised. It is not production work, and the results are specific to the course environment.

The architecture is conceptual and was built from public sources. It is not M.C. Dean's deployed design.

Back to the [index of academic projects](../README.md).
