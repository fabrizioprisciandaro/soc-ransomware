# Response & Recovery Plan

This plan is a recommended response for the fictional scenario. It does not claim that actions have been executed.

| Phase | Action | Owner | Exit criterion |
|---|---|---|---|
| Containment | Isolate WS-FIN-023 using approved EDR/network controls | SOC / Endpoint | Endpoint network isolation confirmed |
| Containment | Restrict SMB from affected endpoint and assess FS-01 | Network / Server | Scope of share impact established |
| Evidence | Preserve process, event, network and file metadata | DFIR / SOC | Evidence register completed |
| Scoping | Hunt for same process ancestry and file-impact behavior | SOC | Candidate affected assets identified |
| Identity | Review account activity and privileged sessions | IAM | Credential exposure assessment documented |
| Recovery | Validate clean backups and recovery points | Backup / Infrastructure | Restore point approved |
| Eradication | Reimage/restore systems after evidence capture | Endpoint / Server | Clean baseline verified |
| Validation | Reconnect in stages and monitor for recurrence | SOC / IT | No recurrence during agreed monitoring window |
| Closure | Document impact, root cause confidence and lessons learned | Incident Commander | Business owner accepts closure |

## Decision points
- Do not power off or wipe a system before considering volatile evidence and incident-response policy.
- Do not restore from backups until integrity and cleanliness are validated.
- Do not declare exfiltration, credential theft or lateral movement without supporting evidence.
