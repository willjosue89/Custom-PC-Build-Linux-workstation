# Post-Installation System Validation

## Objective

Verify hardware recognition, storage health, processor
capabilities, memory configuration and network connectivity
following Ubuntu Linux deployment.

---

## 1. System Information

Reviewed detailed system information to confirm hardware
recognition and operating system configuration.

| Component | Verified Configuration |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Processor | AMD Ryzen 5 5500 |
| Motherboard | Gigabyte B550 EAGLE WIFI6 |
| Memory | 16 GB DDR4 |
| Graphics | AMD Radeon RX 580 |
| BIOS Version | F3 |

![Detailed System Information](27-ubuntu-detailed-system-information.png)

---

## 2. Storage and Partition Verification

Inspected the NVMe storage device, partition structure,
filesystems and mount points.

| Parameter | Result |
|---|---|
| Storage Device | Kingston NV3 NVMe |
| Capacity | 1 TB |
| Device Identifier | /dev/nvme0n1 |
| Partition Table | GPT |
| EFI Filesystem | FAT32 |
| EFI Mount Point | /boot/efi |
| Root Filesystem | Ext4 |
| Root Mount Point | / |

![Storage Verification](28-ubuntu-storage-verification.webp.png)

---

## 3. SSD Health Diagnostics

Reviewed NVMe SMART diagnostic information using
smartmontools to assess drive health and reliability.

| Diagnostic Metric | Result |
|---|---|
| SMART Health Assessment | PASSED |
| Temperature | 40°C |
| Percentage Used | 0% |
| Media and Data Integrity Errors | 0 |
| Unsafe Shutdowns | 10 |

The drive passed its reported health assessment with
no recorded media or data integrity errors.

The unsafe shutdown counter was documented for future
monitoring.

![SSD Health Verification](29-ubuntu-ssd-health-verification.webp.png)

---

## 4. Processor and Virtualization Verification

Verified processor topology and hardware-assisted
virtualization capabilities.

| Parameter | Result |
|---|---|
| Processor | AMD Ryzen 5 5500 |
| Architecture | x86_64 |
| Physical Cores | 6 |
| Logical Processors | 12 |
| Virtualization | AMD-V |

Hardware-assisted virtualization supports the deployment
of virtual machines for cybersecurity training and
server administration.

![CPU Virtualization Verification](30-ubuntu-cpu-virtualization-verification.webp.png)

---

## 5. Memory Verification

Reviewed system memory allocation and installed capacity.

| Parameter | Result |
|---|---|
| Installed Memory | 16 GB |
| Memory Type | DDR4 |
| Memory Modules | 2 x 8 GB |
| Reported Configured Speed | 2133 MT/s |

![Memory Verification](31-ubuntu-memory-verification.webp.png)

### Physical Memory Slot Configuration

Inspected memory module placement and configuration
across the motherboard's memory channels.

![Memory Slot Configuration](32-ubuntu-memory-slot-configuration.webp.png)

---

## 6. Network Adapter Verification

Identified network hardware and associated Linux drivers.

The workstation includes:

- Realtek RTL8851BE wireless network adapter.
- Gigabit Ethernet controller.
- Additional USB wireless connectivity.

![Network Adapter Verification](33-ubuntu-network-adapter-verification.webp.png)

---

## 7. Network Interface Inspection

Examined network interfaces, operational states and
assigned IP addresses.

The inspection helped distinguish active interfaces
from disconnected or inactive network adapters.

![Network Interface Verification](34-ubuntu-network-interface-verification.webp.png)

---

## 8. Routing Table Verification

Inspected the Linux routing table to identify the
default gateway, network routes and outgoing interface.

This verification established how the workstation
routes traffic to external networks.

![Routing Table Verification](35-ubuntu-routing-table-verification.webp.png)

---

## Validation Summary

| Validation Area | Result |
|---|---|
| Operating System Deployment | Successful |
| Hardware Recognition | Verified |
| NVMe Storage Detection | Verified |
| Filesystem Configuration | Verified |
| SSD SMART Assessment | Passed |
| Processor Topology | Verified |
| Virtualization Support | Verified |
| Memory Capacity | Verified |
| Network Adapter Detection | Verified |
| Routing Configuration | Verified |

## Technical Skills Demonstrated

- Linux system administration
- Hardware diagnostics
- SMART storage analysis
- Filesystem and partition inspection
- CPU architecture verification
- Hardware-assisted virtualization
- Memory configuration analysis
- Network interface diagnostics
- TCP/IP routing analysis
- Technical documentation

## Lessons Learned

Post-installation validation provided an opportunity to
compare detected hardware against the original build
specifications and establish a baseline for future
troubleshooting.

The workstation was subsequently used to deploy virtual
machines for Linux server administration, networking,
and cybersecurity projects.
