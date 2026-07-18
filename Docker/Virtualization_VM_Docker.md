# Virtualization & VM vs Docker

## Virtualization

**Definition:**\
Virtualization is the process of creating **virtual versions of physical
resources** (CPU, RAM, Disk, Network, Computer).

The goal is to allow **multiple isolated computers (VMs)** to run on a
single physical machine.

---

## Hypervisor

A **hypervisor** is software that creates and manages Virtual Machines
by virtualizing hardware.

### Type 1 (Bare-metal)

```text
VMs
↓
Hypervisor
↓
Hardware
```

- Runs directly on hardware
- Better performance
- Used in cloud/data centers

Examples: - VMware ESXi - Hyper-V Server - KVM - Xen

---

### Type 2 (Hosted)

```text
VM
↓
Hypervisor (Application)
↓
Host OS
↓
Hardware
```

- Runs as an application on an existing OS
- Easier for development/testing
- Slightly more overhead

Examples: - VirtualBox - VMware Workstation - Parallels

**Important:** Even though it runs on top of an OS, it is still
**hardware virtualization** because it presents **virtual hardware** to
the guest OS.

---

## Hardware Virtualization vs OS-level Virtualization

### Hardware Virtualization (VMs)

Virtualizes: - CPU - RAM - Disk - Network - BIOS/UEFI

Each VM: - Has its own kernel - Boots its own OS - Thinks it has a real
computer

Example: - Windows host → Ubuntu VM - Linux host → Windows VM

---

### OS-level Virtualization (Docker)

Virtualizes: - Processes - Filesystem - Network namespaces - User
namespaces

Containers: - Share the host kernel - Do **not** boot an OS - Start
almost instantly

---

## Docker Architecture

```text
Containers
↓
Docker Engine
↓
Host OS Kernel
↓
Hardware
```

No guest OS. No guest kernel.

---

## VM Architecture

```text
Guest OS
↓
Virtual Hardware
↓
Hypervisor
↓
Host OS (Type 2 only)
↓
Hardware
```

---

## Biggest Difference

### VM

- Virtualizes **hardware**
- Full operating system
- Own kernel
- GBs in size
- Slower startup
- Strong isolation

### Docker

- Virtualizes the **operating system**
- No guest OS
- Shares host kernel
- MBs in size
- Starts in seconds
- Lightweight

---

## Interview Trick Question

**Q: If VirtualBox runs on Windows, why isn't it OS-level
virtualization?**

**Answer:** Because VirtualBox still creates **virtual hardware** (CPU,
RAM, Disk, NIC, BIOS). The guest OS believes it is running on a physical
machine. The location of the hypervisor does **not** determine the
virtualization type.

---

## Another Trick Question

**Q: Can Docker run Windows inside a Linux container?**

**Answer:** No.

Containers share the host kernel. Windows requires the Windows kernel,
Linux containers use the Linux kernel.

VMs can run different operating systems because they emulate hardware.

---

## Docker Desktop on Windows

```text
Hardware
↓
Windows
↓
Hyper-V / WSL2
↓
Tiny Linux VM
↓
Docker Engine
↓
Containers
```

Docker itself does **not** use a hypervisor.

Docker Desktop uses a tiny Linux VM because Linux containers require a
Linux kernel.

---

## One-liners

- **Virtualization** = Creating multiple virtual computers from one
  physical computer.
- **Hypervisor** = Software that virtualizes hardware.
- **VM** = Virtual computer with its own operating system.
- **Container** = Isolated process sharing the host kernel.
- **Type 1** = Hypervisor on hardware.
- **Type 2** = Hypervisor on top of an OS.
- **Docker** = OS-level virtualization.
- **VMs** = Hardware virtualization.

---

## 30-Second Interview Summary

> A VM virtualizes hardware, allowing each guest to run its own
> operating system and kernel. A hypervisor can run directly on hardware
> (Type 1) or as an application on a host OS (Type 2), but both perform
> hardware virtualization. Docker uses OS-level virtualization by
> sharing the host kernel and isolating processes, making containers
> much lighter and faster than VMs.
