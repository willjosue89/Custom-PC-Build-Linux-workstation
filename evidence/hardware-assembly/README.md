# Hardware Assembly

## Objective

Build a custom desktop workstation capable of supporting Linux
administration, virtualization, cybersecurity training, and
software development.

## Hardware Specifications

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 5 5500 |
| CPU Architecture | 6 cores / 12 threads |
| Motherboard | Gigabyte B550 EAGLE WIFI6 |
| Memory | 16 GB DDR4 (2 x 8 GB) |
| Storage | Kingston NV3 1 TB NVMe SSD |
| Graphics Card | AMD Radeon RX 580 8 GB |
| CPU Cooler | Thermalright Peerless Assassin |
| Operating System | Ubuntu Linux |

---

## 1. Motherboard, CPU and Memory Installation

Prepared the motherboard and installed the processor and
memory modules as part of the initial hardware assembly.

### Technical considerations

- AM4 processor and motherboard compatibility.
- Processor orientation and socket alignment.
- Memory module placement.
- Dual-channel memory configuration.

![Motherboard CPU and RAM](01-motherboard-cpu-ram.webp.jpg)

---

## 2. CPU Cooling System

Selected an aftermarket air cooler to support thermal
management during virtualization and sustained workloads.

![CPU Air Cooler](02-cpu-air-cooler.webp.jpg)

### Thermal Paste and Cooler Installation

Applied thermal paste and installed the CPU cooling assembly
to facilitate heat transfer between the processor and heatsink.

![CPU Cooler Installation](03-cpu-cooler-thermal-paste.webp.jpg)

### Technical considerations

- Thermal conductivity.
- Heatsink mounting pressure.
- Fan orientation.
- Component clearance.

---

## 3. NVMe Storage Installation

Installed a Kingston NV3 1 TB NVMe solid-state drive
into the motherboard's M.2 interface.

The drive serves as the workstation's primary storage
device for Ubuntu, applications, and virtual machines.

![NVMe SSD Installation](04-m2-nvme-ssd-installation.webp.jpg)

### Technical considerations

- M.2 interface compatibility.
- PCI Express storage connectivity.
- Physical drive alignment and mounting.
- Storage detection during system startup.

---

## 4. Chassis Preparation and Airflow

Prepared the computer chassis for motherboard installation,
component mounting, and cable routing.

![Chassis Preparation](05-pc-case-and-cooling-preparation.webp.jpg)

### Airflow Management

Evaluated the internal chassis layout and available airflow
paths to support component cooling.

![Chassis Interior](06-chassis-interior-and-airflow.webp.jpg)

---

## 5. Motherboard Installation

Mounted the motherboard inside the chassis and organized
the components for subsequent power and data connections.

![Motherboard Installation](07-motherboard-installation-and-assembly.webp.jpg)

### Cable Management

Routed cables through the rear of the chassis to reduce
obstructions and improve accessibility during maintenance.

![Cable Management](08-rear-cable-routing-and-management.webp.jpg)

---

## 6. CPU Power Connection

Identified and connected the dedicated CPU power cable
to the motherboard.

![CPU Power Connection](09-cpu-power-connector-installation.webp.jpg)

### Technical considerations

- EPS CPU power connector identification.
- Connector orientation and alignment.
- Proper cable seating.
- Differentiation between CPU and PCIe power connectors.

---

## 7. Graphics Card Installation

Prepared the AMD Radeon RX 580 for installation into
the motherboard's PCI Express expansion slot.

![Graphics Card Preparation](10-graphics-card-preparation.webp.jpg)

Installed the graphics card and connected its external
power supply cable.

![Graphics Card Installation](11-graphics-card-installation-and-power-connection.webp.jpg)

### PCIe Power Cable Identification

Identified the appropriate PCIe power connector required
by the graphics card.

![PCIe Power Cable](12-pcie-power-cable-identification.webp.jpg)

---

## 8. Front Panel Connectivity

Identified the chassis front panel connectors responsible
for power control, reset functionality, and activity indicators.

![Front Panel Connectors](13-front-panel-connector-identification.webp.jpg)

### Motherboard Header Identification

Located the motherboard's front panel connection headers.

![Motherboard Headers](14-motherboard-front-panel-headers.webp.jpg)

Reviewed the front panel pin assignments to determine
the appropriate connector locations.

![Front Panel Pinout](15-front-panel-header-pinout.webp.jpg)

![Header Identification](25-motherboard-front-panel-header-identification.webp.jpg)

### Front Panel Components

| Connector | Function |
|---|---|
| Power SW | System power control |
| Reset SW | Hardware reset |
| Power LED | System power indicator |
| HDD LED | Storage activity indicator |

LED connectors require correct polarity. Mechanical power
and reset switches do not require a specific polarity.

---

## Assembly Outcome

The workstation successfully completed its initial
power-on sequence and reached the firmware interface.

Subsequent project stages included boot troubleshooting,
Ubuntu installation, hardware diagnostics, and system
validation.

## Technical Skills Demonstrated

- Computer hardware installation
- Component compatibility assessment
- CPU and memory installation
- Thermal management
- NVMe storage installation
- PCI Express expansion card installation
- Power connector identification
- Motherboard header interpretation
- Cable management
- Technical documentation

## Lessons Learned

The assembly process reinforced the importance of consulting
hardware documentation, identifying connectors correctly,
and understanding the relationship between individual
components and overall system functionality.

Organized cable routing and clearly documented connections
also simplify future maintenance and hardware troubleshooting.
