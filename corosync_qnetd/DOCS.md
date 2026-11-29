# Corosync QNetd

Runs `corosync-qnetd`, the arbiter half of a Proxmox QDevice, on your Home Assistant host. It gives a two-node (or other even-sized) Proxmox cluster a third vote, so the cluster stays quorate when one node is down.

- qnetd listens on **TCP 5403** on the host network.
- Its certificate database and the SSH host key live in the add-on's `/data`, so updates and restarts don't break the QDevice.

## Configuration

```yaml
ssh_port: 2222
authorized_keys: []
```

### `authorized_keys`

Public SSH keys allowed to log in as root. **This option is the on/off switch for SSH:**

- **Empty (`[]`, the default):** sshd does not run. Only TCP 5403 is open. This is the normal state.
- **One or more keys:** sshd starts on `ssh_port` and accepts only those keys. Passwords and keyboard-interactive login are disabled.

SSH is needed only while you run `pvecm qdevice setup` (or re-run it later). Proxmox uses it to copy the cluster certificates into the add-on. qnetd doesn't need SSH to work.

### `ssh_port`

The port sshd listens on while it's on. The default is `2222`, because the host network is shared with Home Assistant and port 22 may already be taken by an SSH add-on.

## Turning SSH on

1. On the Proxmox node you'll run setup from, print its root public key:
   ```
   cat /root/.ssh/id_rsa.pub
   ```
   Use `id_rsa.pub` specifically, because that's the key `pvecm` connects with. Proxmox creates it when the cluster is created.
2. In Home Assistant, open this add-on and go to the **Configuration** tab.
3. Open the **⋮** menu on the Options card and choose **Edit in YAML**. Long keys are easier to paste here than in the form view. Add the key as a list item:
   ```yaml
   ssh_port: 2222
   authorized_keys:
     - ssh-rsa AAAAB3NzaC1yc2E...rest-of-key... root@nas
   ```
   Paste the entire line from step 1 as a single list item. For more than one node, add one `-` item per key.
4. Click **Save**, then **Restart** the add-on. Options only take effect on start.
5. Check the **Log** tab. You should see:
   ```
   [qnetd] Starting sshd on port 2222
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
3. **Save** and **Restart**. The log should say `No authorized_keys set; sshd disabled`.

Leave SSH off unless you're re-running `pvecm qdevice setup`, for example after rebuilding a node or adding one to the cluster.

## Troubleshooting

- **`corosync-qdevice-net-certutil: command not found`** during setup: `corosync-qdevice` isn't installed on one or more nodes.
- **`pvecm` can't connect:** check that the add-on log shows sshd started, that `/root/.ssh/config` sets the port, and that your firewall allows the Proxmox nodes to reach the HA host on `ssh_port` and 5403.
- **Node shows `A,NV,NMW`:** the nodes can reach qnetd, but the QDevice isn't voting. Check the add-on log for TLS or certificate errors.
