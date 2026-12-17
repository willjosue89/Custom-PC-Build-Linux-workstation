# Custom PC Build & Linux Workstation

![Status](https://img.shields.io/badge/Status-Completed-success)
![OS](https://img.shields.io/badge/OS-Ubuntu%20Linux-orange)
![Virtualization](https://img.shields.io/badge/Virtualization-AMD--V-blue)
![Documentation](https://img.shields.io/badge/Evidence-35%20Images-informational)

## Project Overview

I built a custom desktop workstation from individual hardware
components, deployed Ubuntu Linux, and performed post-installation
diagnostics to verify system functionality.

The workstation serves as my primary environment for IT
administration, virtualization, networking, cybersecurity
training, and software development.

This project documents the complete deployment process,
including physical assembly, firmware configuration,
boot troubleshooting, operating system installation,
and hardware validation.

## Project Highlights

- Assembled a custom AMD-based desktop workstation.
- Configured and investigated BIOS/UEFI boot settings.
- Troubleshot installation media and GRUB bootloader errors.
- Deployed Ubuntu Linux as the primary operating system.
- Verified NVMe SSD health using SMART diagnostics.
- Validated processor, memory and virtualization capabilities.
- Inspected network interfaces, drivers and routing tables.
- Documented the deployment through 35 photographs and screenshots.

---

## Hardware Specifications

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 5 5500 |
| CPU Configuration | 6 Cores / 12 Threads |
| Motherboard | Gigabyte B550 EAGLE WIFI6 |
| BIOS Version | F3 |
| Memory | 16 GB DDR4 (2 x 8 GB) |
| Storage | Kingston NV3 1 TB NVMe |
| Graphics Card | AMD Radeon RX 580 8 GB |
| CPU Cooling | Thermalright Peerless Assassin |
| Operating System | Ubuntu 26.04.1 LTS |
| Virtualization | AMD-V |
| Partition Table | GPT |
| Root Filesystem | Ext4 |

---

## Project Documentation

Each section contains technical procedures, supporting evidence
and documented findings.

| Phase | Documentation | Evidence |
|---|---|---|
| 01 | [Hardware Assembly](evidence/hardware-assembly/) | 16 images |
| 02 | [BIOS and Troubleshooting](evidence/bios-and-troubleshooting/) | 8 images |
| 03 | [Ubuntu Installation](evidence/ubuntu-installation/) | 2 images |
| 04 | [System Validation](evidence/system-validation/) | 9 images |

---

## 1. Hardware Assembly

Installed the motherboard, processor, memory, CPU cooler,
NVMe SSD and graphics card. Completed power connections,
front panel wiring and cable management.

![Hardware Assembly](evidence/hardware-assembly/07-motherboard-installation-and-assembly.webp.jpg)

[View complete hardware assembly documentation](evidence/hardware-assembly/)

---

## 2. Troubleshooting and Diagnostics

During deployment, I encountered technical challenges involving
installation media preparation, firmware boot selection and
filesystem recognition.

| Issue | Diagnostic Approach | Outcome |
|---|---|---|
| Disk formatting error | Investigated partitioning and installation media | Reached Ubuntu installer |
| Firmware configuration | Reviewed POST and UEFI settings | Accessed boot selection |
| GRUB filesystem error | Investigated partitions and EFI contents | Successfully progressed to installation |
| Storage recognition | Inspected partition layout and SMART data | Verified operational NVMe storage |

![GRUB Troubleshooting](evidence/bios-and-troubleshooting/19-grub-bootloader-troubleshooting.webp.jpg)

[View complete troubleshooting documentation](evidence/bios-and-troubleshooting/)

---

## 3. Ubuntu Linux Deployment

Successfully installed Ubuntu Linux and established a
functional desktop workstation configured for technical
training and virtualization.

![Ubuntu System Information](evidence/ubuntu-installation/26-ubuntu-system-information.png)

[View Ubuntu installation documentation](evidence/ubuntu-installation/)

---

## 4. System Validation

Performed post-installation diagnostics to verify hardware
recognition and establish a system baseline.

| Validation | Result |
|---|---|
| Operating System Startup | Passed |
| NVMe Storage Detection | Passed |
| SSD SMART Assessment | Passed |
| Media and Data Integrity Errors | 0 |
| Memory Detection | 16 GB |
| Processor Detection | 6 Cores / 12 Threads |
| Hardware Virtualization | Verified |
| Network Adapter Recognition | Verified |
| Routing Configuration | Verified |

![System Validation](evidence/system-validation/27-ubuntu-detailed-system-information.png)

[View complete system validation documentation](evidence/system-validation/)

---

## Tools and Technologies

| Category | Tools and Technologies |
|---|---|
| Operating Systems | Ubuntu Linux, Windows |
| Firmware | BIOS, UEFI, fTPM |
| Boot Management | GRUB, Rufus |
| Storage | NVMe, GPT, FAT32, Ext4 |
| Diagnostics | smartmontools, Windows Disk Management |
| Networking | TCP/IP, DHCP, routing tables |
| Virtualization | AMD-V, Oracle VirtualBox |
| Documentation | GitHub, Markdown |

---

## Technical Skills Demonstrated

### Hardware and IT Support

- Computer hardware assembly
- Component compatibility assessment
- Hardware installation and configuration
- Power delivery and cable management
- Technical troubleshooting

### Linux Administration

- Operating system deployment
- Command-line diagnostics
- Filesystem and storage management
- Hardware information analysis
- Driver and interface verification

### Networking

- Network adapter identification
- IP addressing
- Interface troubleshooting
- Default gateway identification
- Routing table analysis

### Professional Skills

- Technical documentation
- Structured problem-solving
- Evidence collection
- System validation
- Troubleshooting methodology

---

## Lessons Learned

This project strengthened my ability to diagnose problems
across multiple layers of a computer system, from physical
hardware connections to firmware, bootloaders and operating
system configuration.

One of the most valuable lessons was learning to distinguish
between installation media problems, boot configuration
issues and potential hardware failures through systematic
investigation.

Post-installation validation also demonstrated the importance
of verifying system health before deploying additional
workloads.

---

## Practical Application

The completed workstation is currently used as a home lab
for practical IT and cybersecurity projects.

Subsequent activities include:

- Virtual machine deployment.
- Ubuntu Server administration.
- SSH configuration and security hardening.
- Firewall implementation.
- Docker container management.
- Network segmentation planning.

### Related Project

[Mi Equipo – iOS Soccer Team Financial Management](https://github.com/willjosue89/mi-equipo-ios)

This ongoing project uses the workstation to host a virtualized
Linux server for secure application infrastructure development.

---

## Author

**William Salvador**

- Bachelor's Degree in Cybersecurity — In Progress
- CompTIA A+ Certified
- CompTIA Network+ Certified
- Currently studying for CompTIA Security+

[GitHub Profile](https://github.com/willjosue89)
