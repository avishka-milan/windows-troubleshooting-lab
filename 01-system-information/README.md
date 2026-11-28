# Windows 11 System Information & Hardware Inventory

A practical IT Support lab demonstrating Windows 11 system identification, hardware inventory, performance monitoring, and storage assessment.

## 1. Project Overview

This project demonstrates a practical IT Support task involving the identification and documentation of Windows 11 operating system and hardware information.

The objective is to collect essential device specifications, review system configuration, inspect hardware performance, and document storage capacity using built-in Windows tools.

This project represents an initial IT Help Desk device inspection that can assist technicians when performing basic system checks and identifying potential issues.

## 2. Project Objectives

- Identify the installed Windows edition, version, and OS build.
- Collect computer hardware specifications.
- Identify processor and memory information.
- Review system configuration using Windows System Information.
- Inspect CPU, memory, and disk utilisation.
- Identify available storage capacity.
- Document technical findings in a professional format.

## 3. Lab Environment

| Component | Details |
|---|---|
| Device Manufacturer | Lenovo |
| Device Model | ThinkPad X1 Carbon 6th Gen |
| Operating System | Windows 11 Pro |
| Processor | Intel Core i5-8250U |
| Installed RAM | 8 GB |
| System Architecture | 64-bit |
| Lab Type | Personal Windows 11 Computer |
| Assessment | System Information & Hardware Inventory |

## 4. Tools Used

The following built-in Windows tools were used:

1. About Windows (`winver`)
2. Windows Settings – System > About
3. System Information (`msinfo32`)
4. Task Manager
5. File Explorer – This PC

## 5. Practical Procedures

### Task 1 – Identify Windows Version

**Objective:** Identify the installed Windows edition, version, and OS build.

**Procedure:**

1. Press `Windows + R`.
2. Enter `winver`.
3. Press `Enter`.
4. Review the About Windows window.
5. Record the Windows version and OS build.

**Collected Results:**

| Property | Result |
|---|---|
| Edition | Windows 11 Pro |
| Version | 23H2 |
| OS Build | 22631.5335 |

### Task 2 – Collect Device Specifications

**Objective:** Identify the computer's hardware specifications.

**Procedure:**

1. Open Windows Settings.
2. Navigate to **System > About**.
3. Review the device specifications.
4. Record the processor, RAM, and system type.

**Collected Results:**

| Property | Result |
|---|---|
| Manufacturer | Lenovo |
| Model | ThinkPad X1 Carbon 6th Gen |
| Processor | Intel Core i5-8250U |
| Installed RAM | 8 GB |
| System Type | 64-bit Operating System, x64-based processor |
| Graphics | Intel UHD Graphics 620 |

### Task 3 – Review System Information

**Objective:** Inspect detailed operating system and hardware configuration.

**Procedure:**

1. Press `Windows + R`.
2. Enter `msinfo32`.
3. Press `Enter`.
4. Review the System Summary section.
5. Identify operating system, processor, memory, and system information.

**Collected Results:**

| Property | Result |
|---|---|
| Operating System | Microsoft Windows 11 Pro |
| Version | 10.0.22631 Build 22631 |
| System Manufacturer | Lenovo |
| System Model | ThinkPad X1 Carbon 6th Gen |
| Processor | Intel Core i5-8250U |
| Installed Physical Memory | 8 GB |
| Available Physical Memory at Capture | Approximately 800 MB |

### Task 4 – Review Hardware Performance

**Objective:** Observe CPU, memory, and disk utilisation.

**Procedure:**

1. Press `Ctrl + Shift + Esc`.
2. Open Task Manager.
3. Review the Processes section.
4. Observe CPU, Memory, and Disk utilisation.
5. Record the displayed values.

**Observed Results at Screenshot Capture:**

| Resource | Utilisation |
|---|---:|
| CPU | 42% |
| Memory | 93% |
| Disk | 65% |
| Network | 0% |

**Technical Observation:**

Memory utilisation was relatively high at 93%, with approximately 800 MB of available physical memory at the time of capture.

Several VirtualBox-related processes were also visible in Task Manager.

Running virtual machines alongside host applications on a computer with 8 GB of RAM can increase memory consumption and potentially contribute to paging and disk activity.

Further investigation would be required to identify individual process memory usage, active virtual machines, and their allocated resources.

### Task 5 – Check Storage Capacity

**Objective:** Review available disk capacity and free storage.

**Procedure:**

1. Open File Explorer.
2. Select This PC.
3. Review the available drives.
4. Record total capacity and available free space.

**Collected Results:**

| Drive | Total Capacity | Available Free Space |
|---|---:|---:|
| `C:` | 224 GB | 5.15 GB |
| `D:` | 250 GB | 248 GB |

**Technical Observation:**

The `C:` drive had approximately 5.15 GB of available free space at the time of assessment.

Limited free space on the system drive may affect Windows updates, temporary file operations, and virtualisation storage.

The `D:` drive had approximately 248 GB of free space, providing an alternative location for storing large files and virtual machine data where appropriate.

## 6. Consolidated System Information

| Category | Collected Information |
|---|---|
| Manufacturer | Lenovo |
| Device Model | ThinkPad X1 Carbon 6th Gen |
| Windows Edition | Windows 11 Pro |
| Windows Version | 23H2 |
| OS Build | 22631.5335 |
| Processor | Intel Core i5-8250U |
| CPU Cores | 4 |
| Logical Processors | 8 |
| Installed RAM | 8 GB |
| System Type | 64-bit |
| Graphics | Intel UHD Graphics 620 |
| Combined Displayed Drive Capacity | Approximately 474 GB |
| `C:` Drive Free Space | 5.15 GB |
| `D:` Drive Free Space | 248 GB |

## 7. Key Findings

The practical assessment identified the following:

1. The computer runs Windows 11 Pro, version 23H2 (OS Build 22631.5335).
2. The device contains an Intel Core i5-8250U processor with 4 cores and 8 logical processors.
3. The system has 8 GB of installed physical memory.
4. Task Manager showed high memory utilisation (93%) during the assessment.
5. Several VirtualBox-related processes were visible during the performance assessment.
6. The `C:` drive had limited available storage (5.15 GB).
7. The `D:` drive had approximately 248 GB of available free space.

These findings provide an overview of the device's configuration and identify areas that may require further troubleshooting.

## 8. Evidence & Screenshots

The following screenshots provide supporting evidence of the system information and assessment procedures.

### 8.1 Windows Version

![Windows Version](./evidence/01-windows-version.jpg)

### 8.2 Device Specifications

![Device Specifications](./evidence/02-device-specifications.jpg)

### 8.3 System Information Summary

![System Information Summary](./evidence/03-system-summary.PNG)

### 8.4 Hardware Performance

![Hardware Performance](./evidence/04-hardware-performance.PNG)

### 8.5 Storage Information

![Storage Information](./evidence/05-storage-information.PNG)

## 9. Skills Demonstrated

- Windows 11 navigation and administration fundamentals.
- Operating system identification.
- Hardware specification collection.
- System configuration inspection.
- Task Manager performance monitoring.
- Basic storage assessment.
- Technical documentation.
- IT Help Desk fundamentals.
- Evidence collection and reporting.

## 10. Assessment Limitations

This assessment represents a snapshot of the computer at the time of data collection.

Performance utilisation and available storage can change depending on running applications and system activity.

No system modifications, troubleshooting resolutions, or performance optimisation procedures were performed as part of this assessment.

## 11. Conclusion

This project provided practical experience in collecting and documenting Windows 11 system information using built-in administrative tools.

The assessment demonstrated how IT Support technicians can identify hardware specifications, review system configuration, monitor resource utilisation, and assess available storage.

The collected information can support initial IT Help Desk assessments, device inventory management, and future troubleshooting activities.

## 12. Project Status

**Status:** Completed – Initial System Information & Hardware Inventory Assessment.

## 13. Future Improvements

The following practical exercises are planned to expand this project:

- Windows startup troubleshooting.
- Windows Update troubleshooting.
- Basic network connectivity troubleshooting.
- Application troubleshooting.
- Windows performance investigation.
- PowerShell system information collection.
- IT Help Desk ticket documentation.

---

**Continuously learning. Practising. Documenting.**
