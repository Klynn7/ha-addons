# Changelog

## 2026.12.21.1

Debian package updates:

- `login.defs` `1:4.17.4-2+deb13u1` → `1:4.17.5-0+deb13u1`
- `passwd` `1:4.17.4-2+deb13u1` → `1:4.17.5-0+deb13u1`

## 2026.12.15.1

Debian package updates:

- `libc-bin` `2.41-12+deb13u5` → `2.41-12+deb13u6`
- `libc6` `2.41-12+deb13u5` → `2.41-12+deb13u6`

## 2026.12.07.1

Debian package updates:

- `corosync-qnetd` `3.0.3-2+b1` → `3.0.3-2+deb13u1`
- `libssl3t64` `3.5.9-1~deb13u1` → `3.5.10-1~deb13u1`
- `openssl-provider-legacy` `3.5.9-1~deb13u1` → `3.5.10-1~deb13u1`

## 2026.11.29.3

- AppArmor: signal rules now match the installed add-on's profile name, which Supervisor prefixes with the repository ID. Still in complain mode.

## 2026.11.29.2

- **No more host networking.** The add-on now publishes only TCP 5403 (qnetd) and 2222 (SSH). This raises the Home Assistant security rating.
- **SSH port moved to the Network section** and is unexposed by default. `ssh_port` is now ignored. To run `pvecm qdevice setup`, set a host port for `2222/tcp` in addition to `authorized_keys` (see Documentation).
- **New AppArmor profile**, shipped in complain mode. It logs instead of blocking while the rules are verified, then switches to enforce in a later release.

## 2026.11.29.1

Debian package updates:

- `login.defs` `1:4.17.4-2` → `1:4.17.4-2+deb13u1`
- `passwd` `1:4.17.4-2` → `1:4.17.4-2+deb13u1`

## 2026.11.25.1

Debian package updates:

- `libzstd1` `1.5.7+dfsg-1` → `1.5.7+dfsg-1+deb13u1`

## 2026.11.23.1

Debian package updates:

- `base-files` `13.8+deb13u7` → `13.8+deb13u8`
- `libc-bin` `2.41-12+deb13u4` → `2.41-12+deb13u5`
- `libc6` `2.41-12+deb13u4` → `2.41-12+deb13u5`
- `libgssapi-krb5-2` `1.21.3-5+deb13u1` → `1.21.3-5+deb13u2`
- `libk5crypto3` `1.21.3-5+deb13u1` → `1.21.3-5+deb13u2`
- `libkrb5-3` `1.21.3-5+deb13u1` → `1.21.3-5+deb13u2`
- `libkrb5support0` `1.21.3-5+deb13u1` → `1.21.3-5+deb13u2`
- `libssl3t64` `3.5.7-1~deb13u3` → `3.5.9-1~deb13u1`
- `openssl-provider-legacy` `3.5.7-1~deb13u3` → `3.5.9-1~deb13u1`

## 2026.11.09.6

Debian package updates:

- `apt` `3.0.3` → `3.0.4`
- `libapt-pkg7.0` `3.0.3` → `3.0.4`
- `zlib1g` `1:1.3.dfsg+really1.3.1-1+b1` → `1:1.3.dfsg+really1.3.1-1+deb13u1`

## 2026.11.03.5

- corosync-qnetd now receives the stop signal directly and shuts down cleanly. Previously `runuser` force-killed it 2 seconds after every stop, logging "Session terminated, killing shell... ...killed."

## 2026.11.03.2

- Log lines are now timestamped in the Home Assistant system timezone (e.g. `2026-11-03 07:55:16 MST`), covering add-on startup messages, sshd and corosync-qnetd output.
- Added `tzdata` to the image so the timezone Supervisor passes in is honored instead of falling back to UTC.

## 2026.11.03.1

- Initial release: corosync-qnetd on Debian trixie (aarch64) as a Proxmox QDevice arbiter on TCP 5403.
- NSS certificate database and SSH host key persist in `/data` across updates.
- Optional key-only sshd (default port 2222) for `pvecm qdevice setup`; runs only while `authorized_keys` is set.
