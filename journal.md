## 2026-12-13: Firewall and isolation lab

**Did**
- Built an OPNsense firewall between an attacker network and a targets network, and proved the isolation with five ping tests and Wireshark captures.

**Learned**
- Rules are checked top to bottom and anything that matches nothing is dropped, so a machine with no address yet (source 0.0.0.0) needs its own DHCP rule.
- Firewall rules run before a request reaches the DHCP server, and the DHCP server only answers on the interfaces it is told to use.
- Traffic between two networks goes through the gateway: the Ethernet destination is the firewall's MAC address, while the IP destination is the real target.

Write-up and evidence: `docs/firewall-isolation-lab.md`

## 2026-12-01: Log parser from scratch

**Did**

- Built a failed-login parser. It reads an SSH `auth.log`, counts failed logins per IP, prints the top 10, exits with code 1 if the file is missing, and skips malformed lines.
- Wrote a small command-line tool that labels IP addresses private, public or invalid, with exit codes a script can check.

**Learned**

- A validator should stop on the first bad item and say yes only after checking all of them. My first version only checked one part of the address.
- String comparisons are case-sensitive, so one capital letter can silently break a check.

**Next**

- Give the log parser `--file` and `--top` options.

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
