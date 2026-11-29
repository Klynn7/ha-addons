# Home Assistant add-ons

[![Add repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FKlynn7%2Fha-addons)

Or add it by hand: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**, then paste `https://github.com/Klynn7/ha-addons`.

## Corosync QNetd (`corosync_qnetd`)

Proxmox QDevice arbiter (`corosync-qnetd`) for an even-node Proxmox cluster, running on the Home Assistant host.

- qnetd listens on TCP 5403 (host network).
- The NSS cert database and SSH host key persist in `/data`, so updates don't break the QDevice.
- sshd only runs while `authorized_keys` is non-empty (key auth only, default port 2222). It's needed only for `pvecm qdevice setup`.

### Updates

`.github/workflows/build.yaml` runs weekly. It builds a probe image and compares its full package list (plus add-on sources) against `corosync_qnetd/build-manifest.txt`. If anything changed, it pushes new per-arch images to GHCR, then bumps `version` in `config.yaml`. Turn on **Auto update** for the add-on in Home Assistant to pick these up.

Run the workflow manually with **force** to publish without changes.

Each release prepends an entry to `corosync_qnetd/CHANGELOG.md` (shown in Home Assistant's update dialog) listing changed Debian packages. For hand-written notes, add an `## Unreleased` section at the top of the changelog; the next release renames it to the new version. Without one, the subjects of commits that changed the add-on since the last release are used.

### Proxmox setup

```
# every node
apt install corosync-qdevice

# setup node: /root/.ssh/config
Host <HA IP>
    Port 2222
    User root

# add the setup node's /root/.ssh/id_rsa.pub to the add-on's authorized_keys, start it, then:
pvecm qdevice setup <HA IP>
pvecm status
```

Afterwards: restart the add-on, then clear `authorized_keys` and restart again to turn sshd off.
