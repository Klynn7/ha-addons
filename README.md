# Home Assistant add-ons

[![Add repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FKlynn7%2Fha-addons)

Or add it by hand: **Settings → Add-ons → Add-on Store → ⋮ → Repositories**, then paste `https://github.com/Klynn7/ha-addons`.

## Corosync QNetd (`corosync_qnetd`)

Proxmox QDevice arbiter (`corosync-qnetd`) for an even-node Proxmox cluster, running on the Home Assistant host.

- qnetd listens on TCP 5403, published as a container port (no host networking).
- Confined by an AppArmor profile (`corosync_qnetd/apparmor.txt`).
- The NSS cert database and SSH host key persist in `/data`, so updates don't break the QDevice.
- SSH is needed only for `pvecm qdevice setup`. It's off unless `authorized_keys` is set **and** `2222/tcp` has a host port in the add-on's Network section.

### Updates

`.github/workflows/build.yaml` runs weekly. It builds a probe image and compares its full package list (plus add-on sources) against `corosync_qnetd/build-manifest.txt` (add-on sources include `config.yaml`, `Dockerfile`, `run.sh` and `apparmor.txt`, since Supervisor only reloads the AppArmor profile on an update). If anything changed, it pushes new per-arch images to GHCR, then bumps `version` in `config.yaml`. Turn on **Auto update** for the add-on in Home Assistant to pick these up.

Run the workflow manually with **force** to publish without changes.

Each release prepends an entry to `corosync_qnetd/CHANGELOG.md` (shown in Home Assistant's update dialog) listing changed Debian packages. For hand-written notes, add an `## Unreleased` section at the top of the changelog; the next release renames it to the new version. Without one, the subjects of commits that changed the add-on since the last release are used.

### Setup and SSH

Full instructions are in [`corosync_qnetd/DOCS.md`](corosync_qnetd/DOCS.md), which Home Assistant also shows on the add-on's **Documentation** tab. That covers turning SSH on from the **Configuration** tab, running `pvecm qdevice setup`, and turning SSH off again.

In short: add the setup node's `/root/.ssh/id_rsa.pub` to `authorized_keys`, give `2222/tcp` a host port under **Network**, and restart. To turn SSH off, undo both and restart.
