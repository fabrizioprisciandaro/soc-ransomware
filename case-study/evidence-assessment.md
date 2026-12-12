# Evidence Assessment

## Evidence register

| Evidence ID | Artifact | Observation | Supports | Does not prove |
|---|---|---|---|---|
| E-01 | Sysmon Event ID 1 | WINWORD opens macro-enabled document | User execution context | Maliciousness of document |
| E-02 | Sysmon Event ID 1 | WINWORD spawns hidden encoded PowerShell | Suspicious process ancestry | Successful payload execution |
| E-03 | Sysmon Event ID 3 | TLS connection to TEST-NET address | Outbound network activity | Real C2 communication |
| E-04 | Sysmon Event ID 1 | PowerShell launches rundll32 with placeholder | Suspicious execution chain | DLL execution details |
| E-05 | Sysmon Event ID 11 | Synthetic `.locked` file events | Ransomware-like file impact in scenario | Actual encryption |
| E-06 | Windows Security 4688 | Synthetic recovery-interference event | Possible recovery inhibition | Exact command/action |
| E-07 | Sysmon Event ID 3 | SMB connection to FS-01 | Endpoint-to-server communication | Successful lateral movement |
| E-08 | Sysmon Event ID 11 | Synthetic file changes on FS-01 | Potential shared-resource impact | Real data loss |
| E-09 | Defender-style Event 1116 | Training detection event | Corroborating scenario alert | Actual Defender tenant alert |

## Evidence quality
- **Source authenticity:** generated for this portfolio; not collected from a real endpoint.
- **Internal consistency:** event sequence, hosts and timestamps are intentionally aligned.
- **External indicators:** 198.51.100.27 is TEST-NET-2, reserved for documentation.
- **Limitations:** no EVTX, PCAP, EDR export, real sample, file hashes or memory image are supplied.

## Analyst discipline
Treat event observations, interpretations and hypotheses separately. In a production investigation, validate each event against original source telemetry and record collection metadata, timezone, hashes and chain of custody.
