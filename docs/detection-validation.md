# Detection validation and alert analysis

Record the UTC start and end times for each check. Run each test separately on its corresponding endpoint. The tables below show the expected results.

## 1. Rule testing with synthetic events

From the repository root on the Wazuh manager, pass each file separately to `wazuh-logtest`. Check the decoded fields in Phase 2 and the matching rule ID in Phase 3. See the [Wazuh rule testing guide](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html).

```bash
sudo /var/ossec/bin/wazuh-logtest < fixtures/windows-positive.json
sudo /var/ossec/bin/wazuh-logtest < fixtures/windows-negative.json
sudo /var/ossec/bin/wazuh-logtest < fixtures/ubuntu-positive.txt
sudo /var/ossec/bin/wazuh-logtest < fixtures/ubuntu-negative.txt
```

| Input | Expected custom rule result |
|---|---|
| Windows positive | `100101` matches |
| Windows negative | `100101` does not match |
| Ubuntu positive | `100102` matches |
| Ubuntu negative | `100102` does not match |

Built-in Wazuh rules may still match the negative controls.

## 2. End-to-end Windows check

Run the following from a PowerShell window on the Windows VM. Each control starts a new PowerShell process and prints a test string.

```powershell
# Positive control
powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-WIN-01'"

# Negative control
powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-BASELINE'"

Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
    StartTime = (Get-Date).AddMinutes(-10)
} -MaxEvents 20 | Select-Object TimeCreated, Message
```

Find the Sysmon Event ID 1 records for both processes. In **Threat Hunting**, set the time range to the test window and filter by `agent.name:"win-endpoint" AND rule.id:"100101"`. Compare the positive alert's `data.win.eventdata.commandLine` and `processGuid` with the local event. Confirm that the negative control generates no alert for this custom rule.

## 3. End-to-end Ubuntu check

Run the following from an existing terminal on the Ubuntu VM.

```bash
# Positive control
/usr/bin/bash -c 'printf "%s\n" SOC-LAB-LNX-01'

# Negative control
/usr/bin/true

sudo ausearch -k soclab_bash -ts recent -i
```

Record the audit serial number, user ID, and process ID for the positive control. In the dashboard, filter by `agent.name:"ubuntu-endpoint" AND rule.id:"100102"` and check `data.audit.exe`, `data.audit.key`, and `data.audit.success`. The rule may also capture other Bash processes in the same time window. Identify the test event by its timestamp, PID, and raw audit serial number when available. Confirm that `/usr/bin/true` generates no alert for this custom rule.

## 4. Triage and evidence

| Check | What the analyst records |
|---|---|
| Alert | UTC timestamp, agent, rule ID, and severity level |
| Windows | User, process, parent process, command line, and process GUID |
| Ubuntu | AUID/UID, PID/PPID, executable, audit key, and serial number |
| Context | Comparison with the planned test window, operator, and expected action |
| Disposition | Expected simulation, unexplained activity, or suspicious activity |

If the positive alert is missing, check the endpoint's local log and agent status first. If the event exists locally and the agent is active, confirm that the custom rule is loaded, check the dashboard time range, and review `/var/ossec/logs/alerts/alerts.json`. Run `sudo tail -n 100 /var/ossec/logs/alerts/alerts.json` on the manager VM to inspect recent alerts.

The ATT&CK tags identify the interpreter execution techniques. Base the disposition on the user, command, and surrounding telemetry. Store live evidence in the local `evidence/` directory and redact personal information from any records you include in your portfolio.
