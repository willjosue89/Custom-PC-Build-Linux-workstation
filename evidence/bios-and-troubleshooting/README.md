# BIOS, UEFI and Hardware Troubleshooting

## Objective

Document the technical challenges encountered during the
deployment of a custom Linux workstation, including storage
preparation, firmware configuration, bootloader diagnostics,
and operating system installation.

## Troubleshooting Environment

| Component | Specification |
|---|---|
| Motherboard | Gigabyte B550 EAGLE WIFI6 |
| Processor | AMD Ryzen 5 5500 |
| Storage | Kingston NV3 1 TB NVMe |
| Firmware | UEFI |
| Target Operating System | Ubuntu Linux |
| Diagnostic Tools | Rufus, GRUB, Windows Disk Management |

---

## 1. Disk Formatting and Installation Media Troubleshooting

### Problem

During the preparation of installation media, Rufus
encountered a disk formatting error.

**Error code:** `0xC0030057`

### Investigation

Reviewed the storage formatting process and partition
configuration associated with the installation media.

The investigation included consideration of:

- Disk partitioning configuration.
- GPT partition tables.
- Filesystem compatibility.
- UEFI boot requirements.
- Bootable installation media preparation.

### Evidence

![Disk Formatting Troubleshooting](16-disk-formatting-troubleshooting.webp.jpg)

### Outcome

Subsequent boot attempts successfully reached the Ubuntu
installation environment. The exact cause of the original
formatting error was not conclusively established.

---

## 2. Initial POST and Firmware TPM Configuration

### Observation

Following hardware assembly, the motherboard completed
its initial Power-On Self-Test (POST) and displayed a
firmware Trusted Platform Module (fTPM) configuration prompt.

### Investigation

Reviewed the firmware notification presented during
initial system startup.

### Evidence

![Initial POST and fTPM Configuration](17-initial-post-ftpm-configuration.webp.jpg)

### Technical Relevance

This stage demonstrated the relationship between processor
initialization, motherboard firmware, and hardware-based
security capabilities.

---

## 3. UEFI Boot Device Selection

### Objective

Identify available boot devices and determine the appropriate
boot entry for operating system installation.

### Investigation

Accessed the motherboard's boot selection interface and
reviewed available UEFI boot entries.

### Evidence

![UEFI Boot Device Selection](18-uefi-boot-device-selection.webp.jpg)

### Technical Relevance

Understanding firmware boot selection is essential when
diagnosing startup failures and operating system deployment
issues.

---

## 4. GRUB Bootloader Troubleshooting

### Problem

During the boot process, the workstation entered the GRUB
command-line environment and encountered a filesystem
recognition issue.

**Observed error:** `Unknown filesystem`

### Investigation

Examined available storage devices and partitions through
the GRUB command-line interface.

The investigation focused on identifying:

- Available disks and partitions.
- Filesystem accessibility.
- EFI boot directories.
- Bootloader files.
- Installation media contents.

### Evidence

![GRUB Bootloader Troubleshooting](19-grub-bootloader-troubleshooting.webp.jpg)

### Findings

The GRUB environment provided additional visibility into
which partitions and files were accessible during the
pre-boot stage.

The filesystem error alone was insufficient to establish
a physical storage failure.

---

## 5. EFI Boot File Identification

### Investigation

Examined accessible filesystem contents to identify EFI
boot files and directories associated with the installation
media.

### Evidence

![EFI Boot File Identification](20-uefi-boot-file-identification.webp.jpg)

### Technical Relevance

This investigation provided practical experience with
the UEFI boot process and the relationship between
firmware, EFI executables, and bootloaders.

---

## 6. UEFI Filesystem Driver Investigation

### Investigation

Continued examining the boot media and filesystem
components associated with UEFI startup.

### Evidence

![UEFI Filesystem Driver Investigation](21-uefi-filesystem-driver-investigation.webp.jpg)

### Technical Relevance

Reviewed how filesystem compatibility and available
firmware drivers can influence access to bootable media.

---

## 7. BIOS Boot Device Selection

### Diagnostic Procedure

Returned to the motherboard firmware interface to review
available boot devices and boot selection options.

### Evidence

![BIOS Boot Device Selection](22-bios-boot-device-selection.webp.jpg)

### Outcome

The workstation subsequently reached the Ubuntu
installation environment, allowing operating system
deployment to proceed.

---

## 8. Windows Disk Management Diagnostics

### Investigation

Used Windows Disk Management as an additional diagnostic
tool to inspect storage devices and partition layouts.

The inspection focused on:

- Disk recognition.
- Partition allocation.
- Storage capacity.
- Volume configuration.
- Visible partition status.

### Evidence

![Windows Disk Management Diagnostics](24-windows-disk-management-diagnostics.webp.jpg)

---

## Final Resolution and Validation

Ubuntu Linux was successfully installed and booted from
the workstation's NVMe SSD.

Post-installation diagnostics confirmed the following:

| Validation | Result |
|---|---|
| Operating system startup | Successful |
| NVMe SSD detection | Successful |
| GPT partition table | Verified |
| EFI system partition | Verified |
| Ext4 root filesystem | Verified |
| SMART health assessment | Passed |
| SSD media and data integrity errors | 0 |

The precise cause of the earlier GRUB filesystem error
was not conclusively isolated. Successful deployment and
subsequent storage diagnostics established that the
workstation was operational.

---

## Troubleshooting Methodology

The project incorporated the following troubleshooting
approach:

1. Identify and document the observed problem.
2. Establish possible causes.
3. Inspect firmware and storage configuration.
4. Examine available diagnostic information.
5. Evaluate boot and installation behavior.
6. Verify system functionality after deployment.
7. Document findings and supporting evidence.

---

## Technical Skills Demonstrated

- BIOS and UEFI configuration
- Power-On Self-Test interpretation
- Firmware TPM awareness
- Operating system deployment
- Bootable media preparation
- GRUB command-line diagnostics
- GPT partitioning
- EFI filesystem identification
- Storage troubleshooting
- Windows Disk Management
- Cross-platform troubleshooting
- Technical documentation

## Lessons Learned

This troubleshooting experience improved my understanding
of the different stages involved in system startup and
operating system deployment.

I learned to investigate installation media, firmware boot
selection, filesystem accessibility, and storage health
individually before drawing conclusions about hardware failure.

Documenting observed errors and verifying the final system
configuration helped establish a repeatable troubleshooting
process.
