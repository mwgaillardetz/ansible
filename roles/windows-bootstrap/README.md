# Windows bootstrap

Configures x64 Windows Pro/Enterprise/Education (10 build 1809 or newer, or 11)
and Windows Server 2019 or newer. Home editions and domain controllers are rejected.
Individual current application releases may require a newer Windows version.

Creates or updates `majinfoo` with password `3232`, adds it to Administrators and
Remote Desktop Users, and grants Remote Desktop logon rights. The password task
uses `no_log`. The defaults intentionally contain the requested plaintext password.
By default the role changes **machine-wide** local password policy to minimum
length 4 with complexity disabled. Domain policies can override these settings.
Override `windows_bootstrap_password` and set
`windows_bootstrap_relax_password_policy: false` to retain stronger policy.

Installs Chocolatey and the latest stable community packages for PowerShell 7,
VLC, Sublime Text 4, qBittorrent, Everything, .NET SDK (including the runtime),
Firefox, 7-Zip, WizTree, Python 3, current Node.js (rather than the LTS package),
and WinSCP. On supported x64 hosts packages select their native architecture;
Python uses the x64 installer. Updates are resolved at deployment time from
Chocolatey, so package availability and upstream download access are required.
Set `windows_bootstrap_package_state: present` to avoid upgrading installed apps.

Installs the Windows OpenSSH client/server capabilities, enables `sshd`, allows
password authentication, and sets the machine-wide SSH `DefaultShell` to
`C:\Program Files\PowerShell\7\pwsh.exe`. This applies to every SSH user, including
`majinfoo`. Enables RDP with Network Level Authentication and TCP firewall rules
for ports 22 and 3389. Override `windows_bootstrap_firewall_remote_addresses`
with trusted addresses or subnets to limit these rules; preexisting firewall
rules are not removed. Existing deny-logon policies can still prevent RDP.

Windows has no universal shell switch that controls every application. For local
interactive use, the role adds an all-users Start menu shortcut and an all-users
Windows PowerShell profile entry that launches PowerShell 7 from ordinary
interactive ConsoleHost sessions, including future users. It sets LocalMachine
execution policy to RemoteSigned so local profiles can run. Command/file and
noninteractive sessions are excluded. `-NoProfile`, user execution policy,
domain policy, custom terminal profiles, and applications explicitly launching
`cmd.exe` can bypass this. The Windows desktop remains Explorer. Set
`windows_bootstrap_interactive_pwsh: false` to skip profile/execution-policy changes.

Enables **server-side** WinRM CredSSP. It does not configure client delegation
or create a new WinRM listener. For Ansible CredSSP connections, install
`pywinrm[credssp]` and select `ansible_winrm_transport: credssp` after bootstrap.

## Run

Use an existing administrator account for the first connection. From an elevated
Windows PowerShell console on the target, enable remoting:

```powershell
Enable-PSRemoting -Force
```

Configure a WinRM HTTPS listener with a trusted certificate for the inventory
below (or use an existing appropriately configured WinRM connection). The
bootstrap account must have administrative rights and `SeBatchLogonRight` for
Windows capability installation. Windows Update/Features on Demand and internet
access must be available. Local-account remote UAC restrictions may need to be
addressed for the bootstrap account.

Install controller dependencies and collections from the repository root:

```sh
python3 -m pip install ansible-core pywinrm
ansible-galaxy collection install -r collections/requirements.yml
```

Example `inventory.ini` (replace the hostname and bootstrap administrator):

```ini
[windows]
new-pc ansible_host=new-pc.example.com

[windows:vars]
ansible_connection=winrm
ansible_user=Administrator
ansible_port=5986
ansible_winrm_scheme=https
ansible_winrm_transport=ntlm
```

```sh
ansible-playbook -i inventory.ini playbooks/bootstrap-windows.yml --ask-pass
```

Use `-e target=new-pc` to select one inventory host. The role reboots when
installers or Windows capabilities report it necessary; override
`windows_bootstrap_reboot: false` to defer those reboots, then reboot manually
before relying on the installed features.

After deployment:

```sh
ssh majinfoo@new-pc.example.com
```

For subsequent Ansible runs over SSH, set `ansible_connection: ssh` and
`ansible_shell_type: powershell` in that host's inventory. The bootstrap is
intended to run over WinRM; changing SSH configuration while provisioning over
SSH can interrupt the connection.

References: [Windows OpenSSH shell configuration](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration),
[Windows capabilities module](https://docs.ansible.com/projects/ansible/14/collections/ansible/windows/win_capability_module.html),
[Chocolatey module](https://docs.ansible.com/projects/ansible/latest/collections/chocolatey/chocolatey/win_chocolatey_module.html),
[CredSSP server configuration](https://learn.microsoft.com/en-us/powershell/module/microsoft.wsman.management/enable-wsmancredssp).
