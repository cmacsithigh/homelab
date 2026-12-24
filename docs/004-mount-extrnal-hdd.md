# Mount external hard drive

For extra storage we have added an external hard drive. This will need to be formatted and permanently mounted in order to work correctly.

## Format drive

### Wipe Existing Signatures

Remove any existing headers and overlapping signatures from the base drive so `fdisk` won't get confused:

```bash
sudo wipefs -a /dev/sda
```

### Partition the Base Drive

Open the partition utility:

```bash
sudo fdisk /dev/sda
```

### Inside the interactive fdisk prompt, press the following keys one after another (press Enter after each):

```md
    g — Creates a fresh, clean GPT partition table.
    n — Creates a new partition.
    Enter — Accepts the default partition number (1).
    Enter — Accepts the default first sector.
    Enter — Accepts the default last sector (allocates the full disk space).
    w — Writes the new partition table and exits.
```

### Force the Kernel to Update

Run partprobe to ensure the operating system immediately registers the new partition layout without requiring a system reboot:

```bash
sudo partprobe /dev/sda
```

### Format the New Partition to ext4

Now that the disk is cleanly partitioned, format your new partition (/dev/sda1) with the ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/sda1
```

## Install NFS

The NFS server playbook runs against `server`. It creates `/mnt/nfs`, reads the
filesystem UUID from `/dev/sda1`, adds the UUID-based mount to `/etc/fstab`,
mounts the drive, and exports `/mnt/nfs` plus `/mnt/nfs/kopiur` (the backup
repository, see [Backup and restore](./008-backup-restore.md)). If your drive
uses a different device path, override `nfs_storage_device`:

```bash
ansible-playbook ./ansible/playbooks/setup_nfs_server.yaml
ansible-playbook ./ansible/playbooks/setup_nfs_server.yaml -e nfs_storage_device=/dev/sdb1
```

## Storage classes

Two NFS subdir provisioners (`gitops/apps/nfs-provisioner`) turn the exports
into storage classes:

| Storage class      | NFS export                    | Disk                       |
| ------------------ | ----------------------------- | -------------------------- |
| `nfs-external-hhd` | `192.168.18.10:/mnt/nfs`      | External HDD on `server`   |
| `nfs-internal-ssd` | `192.168.18.14:/mnt/data/nfs` | Internal SSD on `rpi5-worker` |

Every PVC in this repository currently uses `nfs-internal-ssd`. The SSD export
on `rpi5-worker` is not created by a playbook; it was set up by hand.

To ensure our cluster worker nodes get NFS client just run the update playbook

```bash
ansible-playbook ./ansible/playbooks/update.yaml
```