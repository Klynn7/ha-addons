# Corosync QNetd

Runs `corosync-qnetd`, the arbiter half of a Proxmox QDevice, on your Home Assistant host. It gives a two-node (or other even-sized) Proxmox cluster a third vote, so the cluster stays quorate when one node is down.

- qnetd listens on **TCP 5403**, published as a container port (no host networking).
- An AppArmor profile confines the add-on, with a tighter sub-profile for qnetd itself.
- Its certificate database and the SSH host key live in the add-on's `/data`, so updates and restarts don't break the QDevice.

## Configuration

SSH has two switches, and **both** must be on for SSH to work.

| Switch | Where | Default |
|---|---|---|
| `authorized_keys` | **Configuration** tab | `[]`, so sshd doesn't run |
| SSH port `2222/tcp` | **Network** section of the Configuration tab | blank, so the port isn't exposed |

SSH is needed only while you run `pvecm qdevice setup` (or re-run it later). Proxmox uses it to copy the cluster certificates into the add-on. qnetd doesn't need SSH to work.

### `authorized_keys`

Public SSH keys allowed to log in as root. While the list is empty, sshd doesn't run. When it has keys, sshd starts and accepts only those keys; passwords and keyboard-interactive login are disabled.

### Network

- **`5403/tcp`, corosync-qnetd:** the port the Proxmox nodes connect to. Leave it at `5403`.
- **`2222/tcp`, SSH:** blank by default. Enter a host port (for example `2222`) only while running setup.

`ssh_port` from older versions is ignored. The host port is now set here.

## Turning SSH on

1. On the Proxmox node you'll run setup from, print its root public key:
   ```
   cat /root/.ssh/id_rsa.pub
   ```
   Use `id_rsa.pub` specifically, because that's the key `pvecm` connects with. Proxmox creates it when the cluster is created.
2. In Home Assistant, open this add-on and go to the **Configuration** tab.
3. Open the **⋮** menu on the Options card and choose **Edit in YAML**. Long keys are easier to paste here than in the form view. Add the key as a list item:
   ```yaml
   authorized_keys:
     - ssh-rsa AAAAB3NzaC1yc2E...rest-of-key... root@nas
   ```
   Paste the entire line from step 1 as a single list item. For more than one node, add one `-` item per key. Click **Save**.
4. In the **Network** section below, enter `2222` for `2222/tcp` and click **Save**.
5. **Restart** the add-on. Options and ports only take effect on start.
6. Check the **Log** tab. You should see:
   ```
   [qnetd] Starting sshd on container port 2222 (expose it under Network)
   ```
   If it says `No authorized_keys set; sshd disabled`, the list is still empty or the add-on wasn't restarted.

## Proxmox setup

On **every** cluster node:

```
apt install corosync-qdevice
```

On the setup node, tell SSH to use the add-on's port. Add this to `/root/.ssh/config`:

```
Host <HA IP>
    Port 2222
    User root
```

Then, with SSH turned on in the add-on:

```
pvecm qdevice setup <HA IP>
pvecm status
```

`pvecm status` should show `Expected votes: 3`, `Total votes: 3`, and `A,V,NMW` for each node.

## Turning SSH off again

1. **Restart** the add-on once first. `pvecm` signs the cluster certificate as root, and the restart hands the certificate database back to the qnetd user.
2. In **Configuration → Edit in YAML**, set:
   ```yaml
   authorized_keys: []
   ```
3. In **Network**, clear the `2222/tcp` field.
4. **Save** and **Restart**. The log should say `No authorized_keys set; sshd disabled`.

Leave SSH off unless you're re-running `pvecm qdevice setup`, for example after rebuilding a node or adding one to the cluster.

## Troubleshooting

- **`corosync-qdevice-net-certutil: command not found`** during setup: `corosync-qdevice` isn't installed on one or more nodes.
- **`pvecm` can't connect:** check that the add-on log shows sshd started, that `2222/tcp` has a host port under **Network**, that `/root/.ssh/config` uses that port, and that your firewall allows the Proxmox nodes to reach the HA host on it and on 5403.
- **Node shows `A,NV,NMW`:** the nodes can reach qnetd, but the QDevice isn't voting. Check the add-on log for TLS or certificate errors.
