# RAID Simulation Project: Technical Concepts Overview

This GitHub Wiki serves as a technical reference for the RAID Simulation project. It covers fundamental concepts and technical terms related to RAID, storage arrays, loop devices, and the attacks simulated in the project. Whether you're a beginner or an experienced developer, this document provides the knowledge needed to understand and work on the project effectively.

---

## Table of Contents

1. [[What is RAID?](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#what-is-raid)](#what-is-raid)
2. [[RAID Levels Explained](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#raid-levels-explained)](#raid-levels-explained)
3. [[Understanding Storage Arrays](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#understanding-storage-arrays)](#understanding-storage-arrays)
4. [[Loop Devices](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#loop-devices)](#loop-devices)
5. [[RAID Metadata](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#raid-metadata)](#raid-metadata)
6. [[Disk Failures and Redundancy](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#disk-failures-and-redundancy)](#disk-failures-and-redundancy)
7. [[Attack Simulation](https://github.com/Het-Joshi/RAIDing-the-Fort/wiki/_new#attack-simulation)](#attack-simulation)

---

## 1. What is RAID?

**RAID** (Redundant Array of Independent Disks) is a data storage virtualization technology that combines multiple physical disk drives into a single logical unit. RAID aims to:
- Improve **performance** by spreading data across disks.
- Enhance **redundancy** by replicating or protecting data from hardware failures.

RAID can be implemented via hardware (dedicated RAID controllers) or software (using utilities like `mdadm` on Linux).

---

## 2. RAID Levels Explained

RAID is categorized into levels, each offering different trade-offs between performance, redundancy, and storage efficiency.

### Common RAID Levels:
1. **RAID 0 (Striping)**  
   - Data is split into chunks and written across multiple disks.  
   - Pros: High read/write performance.  
   - Cons: No redundancy; single disk failure results in data loss.

2. **RAID 1 (Mirroring)**  
   - Identical copies of data are written to two or more disks.  
   - Pros: High redundancy and reliability.  
   - Cons: 50% storage efficiency (e.g., two 1TB disks provide 1TB usable storage).

3. **RAID 5 (Striping with Parity)**  
   - Combines striping and parity to provide redundancy. Parity information is distributed across all disks.  
   - Pros: Good performance and redundancy, with minimal storage overhead.  
   - Cons: Can only tolerate one disk failure; degraded performance during rebuild.

4. **RAID 6 (Double Parity)**  
   - Similar to RAID 5 but uses two parity blocks, allowing two disk failures.  
   - Pros: Increased fault tolerance.  
   - Cons: Higher storage overhead and slower write performance.

---

## 3. Understanding Storage Arrays

A **storage array** is a system that combines multiple physical disks into a single unit, often managed as a RAID array. Key concepts include:

- **Disks:** Physical or virtual drives used to store data.
- **Striping:** Splitting data into chunks and distributing them across disks for parallel read/write operations.
- **Mirroring:** Duplicating data across multiple disks for redundancy.
- **Parity:** A mathematical checksum used to reconstruct lost data in case of disk failure.

---

## 4. Loop Devices

### What is a Loop Device?

A **loop device** is a pseudo-device in Linux that allows a file to be mounted as if it were a physical disk. It is often used in testing environments where physical disks are unavailable or impractical.

### How Loop Devices Work:

- A loop device maps a file to `/dev/loopX` (e.g., `/dev/loop0`).
- Tools like `losetup` are used to set up and manage loop devices.
- RAID arrays can be created on loop devices to simulate physical disks without requiring actual hardware.

#### Example:
```bash
losetup /dev/loop0 file1.img
losetup /dev/loop1 file2.img
```

In this example, `file1.img` and `file2.img` act as virtual disks mapped to `/dev/loop0` and `/dev/loop1`.

---

## 5. RAID Metadata

RAID arrays store **metadata** on disks to maintain information about the array's configuration and status. This metadata is crucial for:

- Identifying the RAID level.
- Tracking disk members of the array.
- Managing array health and rebuild operations.

### Clearing Metadata:
To reuse disks in a RAID array, existing metadata must be cleared:
```bash
mdadm --zero-superblock /dev/loop0
```

---

## 6. Disk Failures and Redundancy

### Disk Failures in RAID:

A **disk failure** occurs when a physical or virtual disk becomes unavailable or inaccessible. RAID arrays use redundancy to mitigate the effects of such failures:

- **RAID 1:** Continues operating with the remaining mirror(s).  
- **RAID 5:** Can rebuild missing data using parity information if only one disk fails.  
- **RAID 6:** Tolerates up to two disk failures due to dual parity.

### Rebuilding Data:
When a failed disk is replaced, the RAID array rebuilds the missing data onto the new disk using parity or mirrored data.

---

## 7. Attack Simulation

The project includes **attack simulations** to demonstrate the vulnerability of RAID arrays to various scenarios:

1. **Disk Corruption Attack:**  
   Corrupts data on a specific disk, affecting array integrity.  

2. **Disk Failure Attack:**  
   Simulates a complete disk failure, removing the disk from the array.  

3. **Multiple Disk Failures ([RAID](https://en.wikipedia.org/wiki/RAID) 5/6 only):**  
   Tests the limits of RAID redundancy by simulating multiple simultaneous failures.

---

## Additional References

1. **`mdadm` Tool**  
   - Utility used for managing RAID arrays on Linux.  
   - Documentation: `man mdadm`.

2. **Loop Device Management**  
   - Command: `losetup`.  
   - Documentation: `man losetup`.

3. **RAID Theory**  
   - Wikipedia: [RAID](https://en.wikipedia.org/wiki/RAID).

4. **Hexadecimal Data**  
   - For analyzing disk content, use tools like `xxd`:
     ```bash
     xxd /dev/loop0
     ```

---

This document should help you understand the core technical concepts required for the RAID simulation project. If you have additional questions or need further details, feel free to open an issue or discuss it with the team.
