## 2026-11-29: Lab Phase 1 and 2

**Did**
- Checked the hardware I have for the lab. Only the 16 GB laptop is usable as a VM host, so the lab runs on it.
- Built `test-ubuntu` in VirtualBox (2 GB RAM, 2 vCPUs, 25 GB disk, NAT), installed Ubuntu Server 24.04.5 LTS with OpenSSH, and updated it.
- Took a snapshot (`clean-install`), deleted `/etc/ssh` on purpose, restored from the snapshot, and confirmed the files came back.
- Full-cloned the VM and renamed the clone's hostname.

**Learned**
- A snapshot is a restore point for one VM. A clone is a separate VM.
- A clone copies everything on the disk, including the hostname and SSH host keys, which should be unique per machine.
- Capture the failing state as well as the fix. I forgot the "broken" screenshot the first time and had to redo the break and restore.

**Next**
- Regenerate the clone's SSH host keys.
- SSH into the VM from the host.

Write-up and evidence: `docs/vm-lab-build.md`
