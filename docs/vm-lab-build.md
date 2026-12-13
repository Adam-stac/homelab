# VM lab build: install, snapshot, break, restore, clone

Date: 2026-11-28 to 2026-11-29
Hypervisor: Oracle VirtualBox on a Windows host
Guest: Ubuntu Server 24.04.5 LTS

## Goal

Build a Linux VM from scratch and prove I can recover it. Specifically: install it, update it, take a snapshot, break something on purpose, restore from the snapshot, and clone the VM.

## 1. Build the VM

| Setting | Value | Why |
|---|---|---|
| Name | `test-ubuntu` | |
| RAM | 2048 MB | Enough for a headless server. The host had about 5 GB free, so giving more would have starved Windows. |
| CPUs | 2 | A VM's CPUs are borrowed from the host's logical processors, capped at this number. They are not reserved. |
| Disk | 25 GB, dynamically allocated (`.vdi`) | Plenty for lab work. The file only grows as the VM uses space. |
| Network | NAT | Default. The VM reaches the internet through the host and is not exposed to my home network. |
| ISO | Ubuntu Server 24.04.5 LTS. |

I unticked "Proceed with Unattended Installation" so that I made the installer choices myself.

## 2. Install and update

- Ran the Ubuntu Server installer from the ISO.
- Selected **Install OpenSSH server** so the machine could be reached remotely.
- Removed the ISO after the install finished so the VM booted from its virtual disk and not the installer again.
- Updated the system with `apt update` and `apt upgrade`.

Checks after first boot:

- `free -h` and `nproc` matched what I gave the VM (about 2 GB, 2 CPUs).
- `df -h` showed `/` at about 11 GB. Ubuntu's guided LVM layout does not use the whole 25 GB disk by default.
- `ss -tln` showed which ports the VM was listening on. SSH (port 22) was the one I expected.

## 3. Snapshot

Took a snapshot named `clean-install` on 2026-11-28 at 23:52. I took it:

- **after** updating, so the restore point is a fully patched system, not a stale one.
- with the VM **powered off**, so the disk state is consistent and not captured mid-write.

A snapshot does not copy the whole disk. VirtualBox freezes the original disk file and writes every later change to a separate differencing file.

## 4. Break it and restore it

The test: delete a directory the system needs, then recover.

**Before.** `/etc/ssh` holds the SSH server and client configuration and the host keys.

```
$ ls /etc/ssh
moduli  ssh_config  ssh_config.d  sshd_config  sshd_config.d
ssh_host_ecdsa_key  ssh_host_ecdsa_key.pub
ssh_host_ed25519_key  ssh_host_ed25519_key.pub
ssh_host_rsa_key  ssh_host_rsa_key.pub  ssh_import_id
```

![01-before](vm-build/01-before.png)

**Broken.**

```
$ sudo rm -rf /etc/ssh
$ ls /etc/ssh
ls: cannot access '/etc/ssh': No such file or directory
```

![02-broken](vm-build/02-broken.png)

**Restore.**

1. `sudo shutdown now` (restoring needs the VM powered off).
2. In VirtualBox: select `clean-install`, click **Restore**.
3. Unticked "Create a snapshot of the current machine state", because I did not want to keep the broken state as a new snapshot.
4. Started the VM and logged in.

**Restored.** `ls /etc/ssh` showed the same file list as before.

![03-restored](vm-build/03-restored.png)

What the restore did: it discarded the differencing file that held everything since the snapshot, including the deletion. The disk went back to exactly how it was at 23:52.

Mistake along the way: my first attempt skipped the screenshot of the broken state, so I had no proof that anything had changed. I repeated the break and restore so the evidence covers all three states. Without the "broken" shot, "before" and "restored" look identical.

## 5. Clone

Made a **full clone** named `test-ubuntu-clone` with the MAC address policy set to **Generate new MAC addresses for all network adapters**.

- A full clone copies the whole virtual disk. A linked clone shares the original's disk and depends on it.
- New MAC addresses avoid two VMs presenting the same network card ID.

![04-two-vms](vm-build/04-two-vms.png)

Observations:

- The clone has its own disk file (`test-ubuntu Clone.vdi`, 25 GB).
- Snapshots belong to the original VM and were not copied to the clone.
- Inside the clone, the hostname was still `test-ubuntu`. The hostname is stored in `/etc/hostname` on the disk, and VirtualBox only changes things outside the OS (the VM name, disk file name and MAC address). I renamed it with:

```
sudo hostnamectl set-hostname test-ubuntu-clone
```

![05-hostname-renamed](vm-build/05-hostname-renamed.png)

- The clone also has the **same SSH host keys** as the original, since they live in `/etc/ssh` on the disk. Two machines with one cryptographic identity is a real problem on a real network. It is why cloud and golden images regenerate host keys on first boot. I have not regenerated them on the clone yet.

## 6. What I learned

- A snapshot is a restore point for one VM. A clone is a second, independent VM.
- Restoring is cheap and fast, which makes it safe to break things on purpose in a lab.
- Cloning copies everything inside the OS, including things that should be unique per machine (hostname, SSH host keys).
