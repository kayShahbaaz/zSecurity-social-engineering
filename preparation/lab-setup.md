# Preparation - Creating a Penetration Testing Lab

## Update Notice

Check for course updates before starting. Tools and OS versions change frequently — some steps may look slightly different from older video recordings. The concepts stay the same.

---

## Lab Overview & Needed Software

The lab is isolated — all attack traffic stays between virtual machines on my own hardware. Nothing touches real networks unless I set it up to.

### What I need

- **VirtualBox** (free) or **VMware** — the virtualization layer
- **Kali Linux** — the attacker machine, has all tools pre-installed
- **Windows VM** — target for client-side and social engineering attacks
- At least **8GB RAM** on the host (4 for Kali, 2–4 for Windows)
- At least **60GB free disk space**

### Network mode

Set all VMs to **NAT Network** or **Host-Only** so they can communicate with each other but are isolated from the real network during attack testing.

---

## Initial Preparation

Before creating VMs:

1. Enable virtualization in BIOS — Intel VT-x or AMD-V
2. Download VirtualBox: `https://www.virtualbox.org`
3. Download Kali Linux (pre-built VirtualBox image): `https://www.kali.org/get-kali/`
4. Download Windows 10/11 ISO: `https://www.microsoft.com/software-download`

> Use the pre-built Kali VirtualBox image — it's faster than installing from ISO and comes ready to use.

---

## Installing Kali Linux as a VM on Windows

```
1. Open VirtualBox → File → Import Appliance
2. Select the downloaded Kali .ova file
3. Review settings → Import
4. Start the VM
   Default credentials: kali / kali
```

### Recommended VM settings for Kali

```
RAM:  2048MB minimum, 4096MB preferred
CPU:  2 cores
HDD:  80GB (dynamically allocated)
Network: NAT (for internet) or Host-Only (for isolated lab)
```

---

## Installing Kali Linux as a VM on Apple Mac OS (Intel & Silicon Chips)

### Intel Macs

Same as Windows — use VirtualBox with the standard Kali x86_64 image.

### Apple Silicon (M1/M2/M3)

```bash
# Use UTM (free, from https://mac.getutm.app)
# Download the Kali Linux ARM64 image from kali.org
# In UTM: New VM → Virtualize → Linux → select Kali ARM64 ISO
# Allocate 4GB RAM, 60GB storage → install normally
```

---

## Installing Kali Linux as a VM on Linux

```bash
# Option 1 — VirtualBox
sudo apt install virtualbox
# Then import the Kali .ova as on Windows

# Option 2 — KVM (faster, native to Linux)
sudo apt install qemu-kvm virt-manager
virt-manager
# New VM → import existing disk image → select Kali .qcow2 image
```

---


_@kayShahbaaz (kayn0x)_
