# Arch Linux + Hyprland
## System Update and Post-Update Maintenance Guide

**Environment:** Arch Linux + Hyprland  
**Package manager:** Pacman  
**Windows filesystem:** NTFS3  
**Automatic mounting:** systemd automount via `/etc/fstab`

---

## 1. Introduction

Arch Linux is a rolling-release distribution. This means the system receives regular updates to packages, libraries, applications, drivers, and the Linux kernel.

Unlike some other Linux distributions, Arch Linux expects users to maintain their systems regularly and understand important changes introduced by updates.

The recommended command for updating the entire system is:

```bash
sudo pacman -Syu
```

However, updating packages does not automatically mean that every running process or kernel component is restarted.

In particular, when the Linux kernel is updated, you should reboot the computer to start using the new kernel and its corresponding modules.

This is important for hardware drivers, filesystem drivers, networking, graphics, and other kernel-dependent components.

---

## 2. Understanding the Kernel Update Problem

### What happened to my Windows drives?

I previously experienced a problem where my automatically mounted Windows drives disappeared after updating Arch Linux.

My `/etc/fstab` configuration was still correct:

```fstab
UUID=B486CF0A86CECBD4 /mnt/Windows-C ntfs3 rw,uid=1000,gid=1000,windows_names,nofail,x-systemd.automount 0 0

UUID=3636234936230A07 /mnt/Windows-D ntfs3 rw,uid=1000,gid=1000,windows_names,nofail,x-systemd.automount 0 0
```

However, both drives failed to mount.

The error message was:

```text
unknown filesystem type 'ntfs3'
```

Further investigation revealed the following:

| Component | Version |
|---|---|
| Running kernel | 7.3.6-arch1-1 |
| Installed kernel modules | 7.3.9-arch1-1 |
| Required NTFS3 module | Missing for running kernel |

I checked the kernel using:

```bash
uname -r
```

Output:

```text
7.3.6-arch1-1
```

Then I checked the installed kernel modules:

```bash
ls /usr/lib/modules/
```

Output:

```text
7.3.9-arch1-1
```

The problem was that my computer was still running the old kernel, but the old kernel's module directory had been replaced during the update.

Consequently, the running kernel could not load the NTFS3 filesystem driver.

The error was confirmed by:

```bash
sudo modprobe ntfs3
```

Output:

```text
FATAL: Module ntfs3 not found in directory /lib/modules/7.3.6-arch1-1
```

### Why does this happen?

When a kernel package is updated:

1. Pacman installs the newer kernel and its modules.
2. The currently running kernel remains in memory.
3. The old kernel modules may be removed or replaced.
4. The old running kernel may no longer be able to load modules from its corresponding module directory.
5. Kernel-dependent functionality can fail until the computer reboots.

This is expected behavior in the normal Arch Linux kernel update process, not necessarily a broken system update.

**Solution:** Reboot after a kernel update so the computer starts using the newly installed kernel.

---

## 3. Before Updating Arch Linux

Before performing an update, check the latest Arch Linux announcements for any manual intervention requirements.

Official Arch Linux news:

https://archlinux.org/news/

This is particularly important because some updates require additional user actions.

---

## 4. Update the Entire System

Open a terminal and execute:

```bash
sudo pacman -Syu
```

Explanation:

- `-S`: Synchronize packages.
- `-y`: Refresh package databases.
- `-u`: Upgrade installed packages.

This performs a full system upgrade.

**Important:** Arch Linux does not support partial upgrades.

Avoid using:

```bash
sudo pacman -Sy
```

followed by installing individual packages without upgrading the entire system.

Always prefer:

```bash
sudo pacman -Syu
```

Read the terminal output carefully. Pay attention to warnings, package conflicts, `.pacnew` files, and instructions requiring manual intervention.

---

## 5. Post-Update Procedure

After the update finishes, follow these steps.

### Step 1: Check the installed kernel package

For the standard Arch Linux kernel:

```bash
pacman -Q linux
```

This displays the installed kernel package version.

If you use another kernel, check the corresponding package, such as `linux-lts` or `linux-zen`.

### Step 2: Check the currently running kernel

```bash
uname -r
```

This displays the kernel currently running in memory.

### Step 3: Check installed kernel module directories

```bash
ls /usr/lib/modules/
```

Compare the running kernel release with the available module directories.

For example:

```text
Running kernel:
7.3.9-arch1-1

Installed modules:
7.3.9-arch1-1
```

These should correspond.

Note that the package version shown by `pacman -Q linux` and the release string shown by `uname -r` use different version formats. Compare the kernel release with the module directory rather than expecting those two strings to be identical.

### Step 4: Reboot if the kernel was updated

If the update installed a new kernel, reboot:

```bash
sudo reboot
```

This ensures that the new kernel is loaded into memory.

**My recommendation:** After a kernel update, reboot before continuing normal work, particularly if you depend on kernel modules for your hardware or filesystems.

---

## 6. Verify the System After Reboot

After logging back into Hyprland, open a terminal.

### Check the running kernel

```bash
uname -r
```

### Check the NTFS3 filesystem driver

```bash
modinfo ntfs3
```

A successful result should show information similar to:

```text
filename: /lib/modules/7.3.9-arch1-1/kernel/fs/ntfs3/ntfs3.ko.zst
description: ntfs3 read/write filesystem
license: GPL
```

The actual version and path will depend on your installed kernel.

### Check whether NTFS3 can load

```bash
sudo modprobe ntfs3
```

Then:

```bash
lsmod | grep ntfs3
```

Note: If NTFS3 is built into the kernel rather than provided as a loadable module, it may not appear in `lsmod`. In that situation, `modinfo` and an actual mount test are more useful.

---

## 7. Verify Automatic Windows Drive Mounting

My Windows partitions use systemd automount through `/etc/fstab`.

Current configuration:

| Drive | Partition | UUID | Mount point |
|---|---|---|---|
| Windows C | nvme0n1p3 | B486CF0A86CECBD4 | /mnt/Windows-C |
| Windows D | nvme0n1p5 | 3636234936230A07 | /mnt/Windows-D |

### Step 1: Check the automount services

```bash
systemctl status 'mnt-Windows\x2dC.automount'
```

```bash
systemctl status 'mnt-Windows\x2dD.automount'
```

When waiting for access, the automount units should normally show:

```text
Active: active (waiting)
```

### Step 2: Access the Windows drives

```bash
ls /mnt/Windows-C
```

```bash
ls /mnt/Windows-D
```

These commands trigger systemd automount.

### Step 3: Verify that the drives are mounted

```bash
findmnt | grep -i Windows
```

You should see both mount points with the NTFS3 filesystem.

### Step 4: Check for failed services

```bash
systemctl --failed
```

This helps identify services that failed during startup or after an update.

---

## 8. Troubleshooting If Windows Drives Fail Again

If the Windows drives do not mount, do not immediately modify `/etc/fstab`.

Diagnose the problem first.

### Check the mount service

```bash
systemctl status 'mnt-Windows\x2dC.mount' --no-pager -l
```

```bash
systemctl status 'mnt-Windows\x2dD.mount' --no-pager -l
```

### Check kernel errors

```bash
sudo journalctl -b -k | grep -iE 'ntfs|I/O error|failed' | tail -40
```

### Check systemd logs

```bash
sudo journalctl -b \
-u 'mnt-Windows\x2dC.mount' \
-u 'mnt-Windows\x2dD.mount' \
--no-pager -n 60
```

### Common errors and possible causes

| Error | Possible cause |
|---|---|
| `unknown filesystem type 'ntfs3'` | NTFS3 driver unavailable |
| `Module ntfs3 not found` | Kernel/module mismatch or missing module |
| `start-limit-hit` | systemd has stopped retrying a repeatedly failing mount |
| `NTFS is hibernated` | Windows Fast Startup or hibernation |
| `wrong fs type` | Filesystem or mount configuration problem |
| `Dependency failed` | A required systemd dependency failed |

### If the kernel and module versions match

If the NTFS3 driver is available but the systemd mount units remain failed, reset their failed states:

```bash
sudo systemctl reset-failed \
'mnt-Windows\x2dC.mount' \
'mnt-Windows\x2dD.mount'
```

Restart the automount units:

```bash
sudo systemctl restart \
'mnt-Windows\x2dC.automount' \
'mnt-Windows\x2dD.automount'
```

Test again:

```bash
ls /mnt/Windows-C
ls /mnt/Windows-D
```

Only do this after resolving the underlying mount error.

**Important:** Do not use `ntfsfix`, force mounting, or formatting as an initial troubleshooting step. If Windows has left a partition hibernated, resolve that condition safely first.

---

## 9. My Recommended Routine After Every System Update

This is the simple routine I intend to follow whenever I update Arch Linux.

**Before updating:**

```bash
# Check Arch Linux announcements
# https://archlinux.org/news/
```

**Perform the full update:**

```bash
sudo pacman -Syu
```

**Check the kernel:**

```bash
pacman -Q linux
uname -r
ls /usr/lib/modules/
```

**If the kernel was updated:**

```bash
sudo reboot
```

**After reboot:**

```bash
uname -r
modinfo ntfs3
```

**Check Windows drives:**

```bash
ls /mnt/Windows-C
ls /mnt/Windows-D
```

**Check failed services:**

```bash
systemctl --failed
```

---

## 10. Important References

The following are official Arch Linux documentation resources.

1. **ArchWiki – System Maintenance**

   https://wiki.archlinux.org/title/System_maintenance

   Covers system upgrades, partial upgrades, rebooting after updates, logs, and general maintenance.

2. **ArchWiki – Kernel**

   https://wiki.archlinux.org/title/Kernel

   Explains Linux kernel packages, kernel installation, and kernel management.

3. **ArchWiki – Kernel Module**

   https://wiki.archlinux.org/title/Kernel_module

   Explains how kernel modules work, where they are stored, and how to inspect them using `uname`, `lsmod`, and `modinfo`.

4. **ArchWiki – General Troubleshooting**

   https://wiki.archlinux.org/title/General_troubleshooting

   Explains problems that can occur after kernel upgrades, including missing kernel modules and filesystem mounting failures.

5. **ArchWiki – Pacman**

   https://wiki.archlinux.org/title/Pacman

   Explains package management and the correct system upgrade procedure.

---

## Final Conclusion

The problem with my Windows drives was not caused by a corrupted partition, incorrect UUID, or broken `/etc/fstab` configuration.

The actual cause was a mismatch between the running Linux kernel and the installed kernel modules after a system update.

The fix was straightforward:

1. Update Arch Linux using `sudo pacman -Syu`.
2. Reboot after a kernel update.
3. Verify that the running kernel and installed modules correspond.
4. Verify the NTFS3 driver.
5. Check that both Windows drives mount correctly.

**The most important lesson: After updating the Linux kernel on Arch Linux, reboot the system to ensure that the new kernel and its modules are being used together.**

This is now my standard post-update maintenance routine for Arch Linux + Hyprland.