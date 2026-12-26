# Persistent GNOME RDP on Ubuntu

The desktop belongs to one Linux account. GDM starts its headless Wayland
session at boot, and the user's `gnome-remote-desktop-headless.service` listens
on TCP 3389. When a second client connects successfully, GNOME disconnects
the first client and keeps the desktop and applications alive. **Disconnect
instead of signing out** when moving between devices.

## Restore on another machine

Use an Ubuntu 26.04 host with systemd, current apt indexes and an existing
non-root account with a home directory. The role installs Ubuntu Desktop
Minimal and GDM. Use SSH or a text console for setup. Save work and log the
desktop user out of any existing graphical session first. A different account
can use the physical console.

Restrict incoming RDP to a trusted network before setup. GNOME listens on all
interfaces. The role leaves firewall policy alone. The original host allows
the home LAN through UFW. On a machine with active UFW and default-deny
inbound policy, a narrower rule for that LAN is
`sudo ufw allow from 192.168.1.0/24 to any port 3389 proto tcp`.
Adapt the subnet and port to your network.

From the repository root, using ansible-core and an SSH account with sudo,
replace the address and username as needed. The trailing comma makes the
address an inline inventory.

```sh
ansible-playbook -i '192.168.1.160,' -u majinfoo -K \
  -e target=all -e rdp_user=majinfoo -e ansible_become_exe=/usr/bin/sudo.ws \
  playbooks/setup-rdp.yml
```

For a local run, replace `-i '192.168.1.160,' -u majinfoo` with
`-i localhost, -c local`. The example uses classic sudo because the installed
sudo-rs prompt timed out with Ansible's `-K`. Omit the executable override
where standard sudo works. With an inventory group named `rdp`, omit
`-e target=all`. Add `--check` to preview. On a bare host the desktop steps
are skipped in check mode until the packages and user bus exist.

The RDP username defaults to `majinfoo` and follows `rdp_user`. Choose a
strong, unique RDP password at the private prompt. Use it in the client
independently of the Linux account password. Leave the prompt blank to keep
saved credentials. To replace them, add `-e rdp_rotate_credentials=true` and
supply the new password. For automation, use an encrypted variables file
containing `rdp_password` with `-e @rdp-vault.yml --ask-vault-pass`.
GNOME uses its own credential store and may fall back to a private file when
a TPM is unavailable.

## What the role configures

- Enables user lingering, graphical boot and `gnome-headless-session@USER.service`.
  The per-user override runs the launcher as the static `gdm` account. This
  fixed a system D-Bus connection failure on boot with `DynamicUser=yes`.
- Disables GDM automatic and timed login, GNOME Desktop Sharing, system
  Remote Login, its user handover unit and the old `rdp-recovery.timer` if
  present. Disables idle locking and automatic sleep for this user, including
  on battery. Anyone with the RDP credentials can access the live desktop.
- Keeps `rdp_port` fixed at 3389 by default. The FreeRDP server registry sets
  `ExtSecurity=0` for the iPhone HYBRID_EX workaround and retains NLA. The role
  stops if an existing registry differs from `files/HKLM.reg`.
- Generates a private key and one-year self-signed certificate under
  `~/.local/share/gnome-remote-desktop/certificates`. It reuses the original
  `~/gnome-headless-trial/certificates` key pair where present. Set
  `rdp_address` before first use if clients use a different IPv4 address from
  the default interface. Rerun within 30 days of expiry for renewal. Verify
  the fingerprint over SSH with `grdctl --headless status` before trusting it.
- Uses Ubuntu packages and preserves installed versions. The original host
  has GNOME Remote Desktop `50.2-0ubuntu0.1+local1` with a local backport of
  `c82b4ed4` for a Remote Login handover defect. The active single-user setup
  bypasses that code path. The role does not install the local build or the
  retired xrdp, Xfce or alternate-port trials.

### Optional Windows VM forward

Add `-e rdp_nightcity=true` on the VM host to install the separate
`nightcity-rdp.socket` and proxy service. The defaults forward the host's
`rdp_address:3390` to `192.168.122.130:3389`. Override
`rdp_nightcity_listen`, `rdp_nightcity_port` and `rdp_nightcity_destination`
as needed. The socket uses `FreeBind=yes` so it can start before the LAN IP
is assigned. The VM and firewall access to 3390 are managed separately.
Leaving the option off leaves existing forwarding untouched.

## Verify switching and recover

1. As the desktop user, check the services and fingerprint over SSH.

   ```sh
   systemctl is-active "gnome-headless-session@$USER.service"
   systemctl --user is-active gnome-remote-desktop-headless.service
   grdctl --headless status
   pgrep -u "$USER" -x gnome-shell
   ```

2. Connect client A, open a text editor and type a marker. Connect client B
   at a different resolution while A is connected. Check that A disconnects,
   B sees the marker and accepts input, and reconnecting A shows B's edits.
   The GNOME Shell PID should stay the same throughout.
3. After a planned reboot, connect before any local graphical login to
   confirm boot startup. A reboot starts a new desktop.

If only the RDP listener is stuck, run the following as the desktop user
over SSH. This disconnects clients while preserving open applications.

```sh
systemctl --user restart gnome-remote-desktop-headless.service
journalctl --user -u gnome-remote-desktop-headless.service -n 50
```

If the desktop itself is absent, inspect
`journalctl -b -u "gnome-headless-session@$USER.service"` and start it with
`sudo systemctl start "gnome-headless-session@$USER.service"`.
