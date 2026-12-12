# Incident IR-2026-0318-004 — Ransomware-like Activity in Finance

**Classification:** Fictional training incident  
**Analyst role:** Junior SOC Analyst (investigation and escalation)  
**Environment:** Simulated Windows endpoint and finance file server  
**Evidence basis:** Synthetic JSONL/CSV telemetry included in this repository

## 1. Executive summary

On 18 March 2026, a finance workstation (`WS-FIN-023`) associated with user `m.rossi` generated a sequence of suspicious events after opening a macro-enabled document. Telemetry shows an Office process spawning hidden PowerShell with an encoded-command placeholder, an outbound TLS connection to a documentation-only IP, a subsequent `rundll32.exe` child process, synthetic `.locked` file-creation events, a simulated recovery-interference command event, and SMB activity toward `FS-01`.

A Defender-style training detection then flags ransomware-like behavior. The SOC opens incident `IR-2026-0318-004` and requests isolation.

**Assessment:** High-confidence malicious-pattern simulation, with potentially critical business impact if the file-share activity were confirmed in a real environment. The dataset does not contain actual encryption, a real malware binary, or evidence of a real compromise.

## 2. Scope and assumptions

| Item | Value |
|---|---|
| Incident ID | IR-2026-0318-004 |
| Detection window | 2026-03-18 09:14–09:22 UTC |
| Primary endpoint | WS-FIN-023 |
| User context | m.rossi |
| Potentially affected server | FS-01 |
| Internal server address | 10.20.5.10 |
| Business area | Finance |
| Data source | Synthetic Sysmon, Windows Security, Defender-style and IR platform events |

All identities and systems are fictional. The external address `198.51.100.27` belongs to TEST-NET-2, reserved for documentation. It must not be treated as a live threat indicator.

## 3. Initial alert and triage

The most significant early signal is the process relationship:

`WINWORD.EXE → powershell.exe → rundll32.exe`

The PowerShell process is described as hidden and uses an encoded-command placeholder. Office applications launching hidden PowerShell are unusual and warrant investigation, particularly when followed by network activity and file-system changes.

Triage priorities:
1. Confirm the parent/child process chain and collect command-line and process identifiers.
2. Establish the initiating user, logon session and source document provenance.
3. Correlate outbound network activity with the process and timestamp.
4. Identify file-system changes and determine whether they are broad, rapid and user-impacting.
5. Check for access to shared storage and other endpoints.
6. Escalate immediately because the simulated events suggest impact to finance data availability.

## 4. Timeline reconstruction

| UTC | Host | Event | Analyst interpretation |
|---|---|---|---|
| 09:14:02 | WS-FIN-023 | WINWORD opens `Q1_Forecast_Update.docm` | Initial user action; not malicious by itself |
| 09:14:19 | WS-FIN-023 | Hidden PowerShell with encoded placeholder spawned by WINWORD | High-priority suspicious process ancestry |
| 09:14:31 | WS-FIN-023 | TLS connection to 198.51.100.27:443 | Network event; IP is documentation-only |
| 09:15:04 | WS-FIN-023 | rundll32 launched with simulated DLL placeholder | Suspicious proxy execution pattern |
| 09:16:42 | WS-FIN-023 | Synthetic `.locked` file creation begins | Simulated file-impact behavior |
| 09:17:10 | WS-FIN-023 | Simulated recovery-interference command event | Potential attempt to inhibit recovery |
| 09:17:46 | WS-FIN-023 | Further synthetic file changes | Expanding impact on endpoint |
| 09:19:22 | FS-01 | SMB connection from endpoint | Potential propagation or access to shared data |
| 09:20:11 | FS-01 | Synthetic file changes on finance share | Potential business-impact escalation |
| 09:21:40 | WS-FIN-023 | Defender-style ransomware behavior detection | Corroborating high-severity signal |
| 09:22:05 | WS-FIN-023 | SOC opens incident and requests isolation | Response escalation |

The full event data is provided in `data/normalized/incident-events.csv`. Times are UTC by construction of the synthetic dataset.

## 5. Evidence analysis

### 5.1 Process execution
The Office-to-PowerShell parent-child relationship is the strongest initial triage signal. Encoded PowerShell is not inherently malicious, but hidden execution from a document editor, followed by additional process activity, materially increases suspicion.

### 5.2 Network activity
The event records an outbound TLS connection to `198.51.100.27:443`. This is a TEST-NET-2 documentation address used only to avoid introducing a real external IOC. In a real investigation, the analyst would correlate DNS, proxy, firewall, TLS metadata, process ID and destination reputation.

### 5.3 File impact
The dataset includes pre-generated `.locked` file creation events on the endpoint and finance server. They represent a ransomware-like impact pattern. No actual file encryption or rename operation was executed.

### 5.4 Recovery interference
A synthetic Windows process event represents attempted interference with recovery mechanisms. The exact destructive command is deliberately omitted. In a real investigation, the analyst would inspect the original command line, process ancestry, security logs and backup telemetry without re-running it.

### 5.5 SMB and potential lateral impact
The endpoint communicates with `FS-01` over SMB. Subsequent synthetic file-change events on the finance share raise the priority from a single endpoint investigation to a potential business-service incident. The available data does not prove credential theft, lateral movement to another workstation, or broad network spread.

## 6. Severity and confidence

**Proposed severity: Critical (training scenario).**

Rationale:
- Simulated file-impact behavior on a finance endpoint and shared server.
- Potential compromise of business-critical data availability.
- Multiple independent telemetry categories align in a short time window.

Confidence is high that the synthetic dataset represents a ransomware-like scenario. In a real incident, confidence in actual encryption, scope, initial access and exfiltration would remain unconfirmed until raw endpoint, file-server and network evidence were validated.

## 7. MITRE ATT&CK mapping

| Behavior in scenario | Candidate technique | Confidence / caveat |
|---|---|---|
| User opens macro-enabled document | T1204.002 — Malicious File | Scenario context; document execution alone is not proof |
| Hidden PowerShell child process | T1059.001 — PowerShell | Strong behavior match in synthetic event |
| rundll32 execution | T1218 — System Binary Proxy Execution | Candidate mapping; exact DLL behavior is simulated |
| Recovery interference | T1490 — Inhibit System Recovery | Represented by synthetic event; exact command omitted |
| Ransomware-like file impact | T1486 — Data Encrypted for Impact | Scenario mapping only; no actual encryption performed |
| SMB access to file server | T1021.002 — SMB/Windows Admin Shares | Network access observed in synthetic data; lateral movement not established |

## 8. Containment and response recommendations

### Immediate
1. Isolate `WS-FIN-023` using approved EDR/network controls, preserving volatile evidence where feasible.
2. Temporarily restrict SMB access from the affected endpoint pending scope assessment.
3. Engage the incident commander, endpoint team, identity team and finance service owner.
4. Preserve endpoint telemetry, process tree, event logs, network metadata and file-server audit records.
5. Identify other systems with matching process ancestry, file-change patterns or related indicators.

### Scope and eradication
1. Determine whether `FS-01` experienced real file modifications and identify affected shares/users.
2. Validate the account context and review authentication activity for `m.rossi` and privileged accounts.
3. Review backup integrity and recovery points before restoration.
4. Identify persistence and initial-access mechanisms using endpoint evidence; do not infer them from this dataset alone.
5. Reimage or restore affected systems only after evidence preservation and authorization.

### Recovery
1. Restore data from verified clean backups.
2. Validate endpoint hardening, application controls, macro policies and least privilege.
3. Reconnect systems in stages with heightened monitoring.
4. Confirm business-owner acceptance and monitor for recurrence.

## 9. Detection and prevention opportunities

- Alert on Office applications spawning hidden or encoded PowerShell.
- Correlate suspicious process ancestry with rapid file modifications.
- Detect unusual bursts of file renames/extensions on endpoints and file servers.
- Monitor suspicious recovery configuration changes.
- Baseline SMB access and alert on unusual endpoint-to-file-server patterns.
- Apply application control, attack surface reduction, least privilege and tested offline/immutable backups.

## 10. What remains unknown

- Whether the document was actually malicious and how it arrived.
- Whether credentials were exposed.
- Whether any data was exfiltrated.
- Whether additional endpoints were affected.
- Whether persistence was established.
- The true file impact and recoverability.

These are explicit investigation questions, not assumed facts.

## 11. Conclusion

The synthetic telemetry supports a coherent ransomware-like incident narrative and demonstrates a defensible SOC workflow: identify suspicious process ancestry, correlate endpoint and network events, assess file impact, escalate based on business risk, preserve evidence and recommend containment and recovery. The case is designed to show analytical reasoning rather than claim real-world incident handling.
