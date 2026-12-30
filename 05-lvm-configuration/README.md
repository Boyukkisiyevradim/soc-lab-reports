# LVM (Logical Volume Manager) Configuration

**Environment:** Ubuntu Server 26.04.1 LTS, VMware Workstation

## Summary

Configured disk management on a second virtual disk attached to an Ubuntu
Server VM: split the disk into a standard partition and an LVM-managed
partition, set up permanent mounts, built a logical volume, resized it
online without data loss, and verified persistence across a full reboot.

## Setup

A 20 GB second disk was added to the VM. Initially added as SCSI, which
caused a boot failure ("Operating System not found") — resolved by
re-adding it as NVMe to match the controller type expected by the VM's
boot order.

```bash
lsblk   # confirms new disk nvme0n2, no partitions yet
```

## Partitioning

Disk split into a 5 GB standard partition and a 15 GB LVM-flagged
partition using GPT:

```bash
parted -s /dev/nvme0n2 mklabel gpt
parted -s /dev/nvme0n2 mkpart data ext4 1MiB 5GiB
parted -s /dev/nvme0n2 mkpart lvm 5GiB 100%
parted -s /dev/nvme0n2 set 2 lvm on
```

## Standard Partition — Format, Mount, Persist

```bash
mkfs.ext4 -L data /dev/nvme0n2p1
mkdir -p /mnt/data
echo "LABEL=data /mnt/data ext4 defaults 0 2" >> /etc/fstab
mount -a
```

Used a filesystem **LABEL** (not the raw device path) in `/etc/fstab`
specifically because device names like `/dev/nvme0n2` can shift on reboot
if disk enumeration order changes — labels remain stable regardless.

## LVM Setup

```bash
pvcreate /dev/nvme0n2p2
vgcreate vg_data /dev/nvme0n2p2
lvcreate -L 8G -n lv_data vg_data
mkfs.ext4 /dev/vg_data/lv_data
mkdir -p /mnt/lvm
echo "/dev/vg_data/lv_data /mnt/lvm ext4 defaults 0 2" >> /etc/fstab
```

Resulting structure:
- `vg_data` volume group: 15 GB total
- `lv_data` logical volume: 8 GB, 7 GB remaining free

## Online Resize (Zero Downtime)

```bash
lvextend -r -L +2G /dev/vg_data/lv_data
```

The `-r` flag resizes the filesystem (`resize2fs`) together with the
logical volume in a single command. Volume grew from 8 GB → 10 GB while
mounted and in active use — test files written before the resize remained
intact and readable afterward, confirming no data loss.

## Reboot Verification

After a full `reboot`, disk device names re-enumerated (the new disk
became `nvme0n1` instead of `nvme0n2`) — but because `/etc/fstab` used a
LABEL for the standard partition and the stable LVM device path
(`/dev/vg_data/lv_data`) for the logical volume, both mounts came back
automatically with no manual intervention, and all data/volume sizes
persisted correctly.

## Key Takeaway

This exercise specifically validates a production-relevant failure mode:
disk device names (`/dev/nvme0n1`, `/dev/sdb`, etc.) are not guaranteed to
stay consistent across reboots, especially after adding/removing storage.
Using LABELs and LVM device-mapper paths in `/etc/fstab` instead of raw
device names avoids boot failures or silently wrong mounts caused by that
reordering.

## Full Report

[Download the original PDF](./LVM_Report_Radim.pdf)
