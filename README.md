# Home SOC Lab

A Blue Team lab designed to collect telemetry from Windows and Ubuntu endpoints in VirtualBox and send it to Wazuh SIEM. The exercises cover event generation, alert validation, analyst triage, and MITRE ATT&CK mapping.

```mermaid
flowchart LR
    W["Windows 11 · Sysmon · Wazuh agent"] -->|"TCP 1514 · Windows events"| M["Ubuntu · Wazuh server / indexer / dashboard"]
    L["Ubuntu · auditd · Wazuh agent"] -->|"TCP 1514 · Linux audit events"| M
    H["Analyst workstation"] -->|"HTTPS 443"| M
```

| Scenario | Telemetry | Wazuh rule | MITRE ATT&CK |
|---|---|---|---|
| WIN-01 · PowerShell process with a lab marker | Sysmon Event ID 1 | `100101` | [T1059.001 · PowerShell](https://attack.mitre.org/techniques/T1059/001/) |
| LNX-01 · Successful Bash execution | auditd SYSCALL | `100102` | [T1059.004 · Unix Shell](https://attack.mitre.org/techniques/T1059/004/) |

1. [Set up VirtualBox and Wazuh](docs/setup.md).
2. [Run the positive and negative controls and review alerts](docs/detection-validation.md).
3. Review the [sample incident response report](reports/sample-incident-report.md) and use the [incident report template](reports/incident-report-template.md) to document a live run.

The sample events are synthetic. For end-to-end validation, confirm that both agents are active and that the positive controls appear in the Wazuh dashboard with the expected rule and ATT&CK technique IDs.
