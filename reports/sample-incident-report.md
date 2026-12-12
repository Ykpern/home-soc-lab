# Sample incident response report · LAB-001

**Data source** · Synthetic events from this repository

**Sample disposition** · Planned test activity

**Wazuh alerts** · The table shows expected rule matches for the synthetic events.

| UTC | Endpoint | Evidence | Expected rule |
|---|---|---|---|
| 2026-12-12 10:00:00 | win-endpoint | Sysmon 1, `powershell.exe`, `Write-Output SOC-LAB-WIN-01`, process GUID ending in `0101` | `100101` · [T1059.001](https://attack.mitre.org/techniques/T1059/001/) |
| 2026-12-12 10:05:00 | ubuntu-endpoint | Audit serial `201`, PID `2101`, AUID `1000`, `exe=/usr/bin/bash`, `success=yes`, `key=soclab_bash` | `100102` · [T1059.004](https://attack.mitre.org/techniques/T1059/004/) |

## Analysis

- **Windows.** The command prints the test marker to the console. The sample event shows the `WIN-ENDPOINT\labuser` account and `explorer.exe` as the parent process. During a live test, confirm the operator and test window, then review any available events with the same process GUID.
- **Ubuntu.** The audit record shows that Bash started successfully. To verify the command arguments during a live test, check the `EXECVE` or `PROCTITLE` record with the same audit serial number and review the operator's test notes. Routine maintenance can also trigger this lab rule.
- **Impact.** The sample records cover process creation and execution. Evaluating any broader impact requires additional telemetry.

## Response and closure

Close the case as an **expected simulation** if the live run matches the authorized operator and planned test window. If the time, user, or command differs, review related events and determine the scope. If evidence of unauthorized impact emerges, document the decision to isolate the VM, preserve relevant evidence, and follow the recovery plan using a clean snapshot after confirming the scope.
