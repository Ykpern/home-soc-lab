# Lab setup

## 1. VirtualBox and networking

Use Oracle VirtualBox, an Ubuntu Server 24.04 x86-64 ISO for both Ubuntu VMs, and a Windows 11 x64 ISO from Microsoft. The Wazuh server resources below follow the [Wazuh Quickstart](https://documentation.wazuh.com/current/quickstart.html) guidance for small deployments. You can use dynamically allocated disks for the endpoints. Leave enough host storage for all three VMs and their snapshots.

| VM | Operating system | vCPU / RAM / disk | Example host-only IP |
|---|---|---|---|
| wazuh-manager | Ubuntu Server 24.04 | 4 / 8 GiB / 50 GB | 192.168.56.10 |
| win-endpoint | Windows 11 x64 | 2 / 4 GiB / 64 GB | 192.168.56.20 |
| ubuntu-endpoint | Ubuntu Server 24.04 | 2 / 2 GiB / 25 GB | 192.168.56.30 |

1. In VirtualBox **Tools → Network**, create a host-only network using the example subnet `192.168.56.0/24`. Assign the host `192.168.56.1/24`. Disable DHCP or keep the static addresses outside the DHCP pool. If this subnet overlaps an existing network, choose a different private subnet and update the addresses throughout the setup.
2. Create all three VMs. Enable EFI, Secure Boot, and TPM 2.0 for Windows 11. On each VM, use NAT temporarily on the first adapter and connect the second adapter to the same host-only network. Leave port forwarding disabled.
3. In each guest, assign the address in the table to the second adapter with a `/24` prefix. Leave its gateway and DNS settings blank. Disconnect the NAT adapters after installing the required packages. See the [VirtualBox user manual](https://download.virtualbox.org/virtualbox/7.2.20/UserManual.pdf) for networking modes.
4. If the Wazuh server has a firewall enabled, allow TCP 1514 for agent traffic and TCP 1515 for enrollment from the host-only network. Allow TCP 443 from the host for dashboard access.

## 2. Wazuh server

On `wazuh-manager`, follow the all-in-one Ubuntu installation in the [Wazuh Quickstart](https://documentation.wazuh.com/current/quickstart.html). The example rules use fields from Wazuh 4.14.

```bash
curl -fSLO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

Store the administrator password securely and keep the installation archive and credentials within the lab. Open `https://192.168.56.10` from the host and verify that the certificate belongs to the lab's Wazuh server.

Copy this repository to the manager VM. From the repository root, confirm the rule IDs are available before installing the custom rules.

```bash
sudo install -o root -g wazuh -m 0640 config/wazuh/home-soc-lab.xml /var/ossec/etc/rules/home-soc-lab.xml
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo systemctl is-active wazuh-manager
```

## 3. Windows agent and Sysmon

1. Open the agent deployment screen in the Wazuh dashboard. In the generated Windows MSI command, use `192.168.56.10` as the manager address and `win-endpoint` as the agent name. See the [Windows agent guide](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html).
2. Download and extract [Microsoft Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon). Put `Sysmon64.exe` temporarily in the root of the repository copy on the Windows VM or use its full path. Run the following in an elevated PowerShell session. If Sysmon is already installed on the VM, save the existing settings first and use `-c` in place of `-i` to load the lab configuration.

```powershell
.\Sysmon64.exe -accepteula -i .\config\sysmon\process-create.xml
Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational'
```

3. Add the [Windows log collection block](../config/wazuh/windows-localfile.xml) inside `<ossec_config>` in `C:\Program Files (x86)\ossec-agent\ossec.conf`. Use the existing entry if the channel is already configured.

```powershell
Restart-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
Test-NetConnection 192.168.56.10 -Port 1514
```

## 4. Ubuntu agent and auditd

1. Run the Linux DEB agent deployment command from the dashboard with the same manager address and `ubuntu-endpoint` as the agent name. See the [Linux agent guide](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html).
2. From the repository root on the Ubuntu endpoint, install auditd and load the rule. The rule records successful executions of `/usr/bin/bash` on the x64 endpoint.

```bash
sudo apt update
sudo apt install auditd
test "$(readlink -f /bin/bash)" = /usr/bin/bash
sudo install -o root -g root -m 0640 config/auditd/60-home-soc-lab.rules /etc/audit/rules.d/60-home-soc-lab.rules
sudo augenrules --load
sudo auditctl -l | grep -F soclab_bash
```

3. Add the [Ubuntu log collection block](../config/wazuh/ubuntu-localfile.xml) inside `<ossec_config>` in `/var/ossec/etc/ossec.conf`. Use the existing entry if audit logs are already collected in the same format. See the [Wazuh auditd configuration guide](https://documentation.wazuh.com/current/user-manual/capabilities/system-calls-monitoring/audit-configuration.html).

```bash
sudo systemctl enable --now wazuh-agent
sudo systemctl restart wazuh-agent
sudo systemctl is-active wazuh-agent
```

Confirm that both agents show as **Active** in the dashboard. Once they are connected, disconnect NAT, take a clean snapshot of each VM, and proceed to [detection validation](detection-validation.md).
