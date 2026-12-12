# Incident Timeline — IR-2026-0318-004

All timestamps are UTC and generated for this fictional scenario.

| Time | Host | Evidence | Priority |
|---|---|---|---|
| 09:14:02 | WS-FIN-023 | WINWORD opens Q1_Forecast_Update.docm | Context |
| 09:14:19 | WS-FIN-023 | WINWORD spawns hidden PowerShell with encoded placeholder | High |
| 09:14:31 | WS-FIN-023 | Outbound TLS to documentation IP 198.51.100.27:443 | High |
| 09:15:04 | WS-FIN-023 | PowerShell launches rundll32 with simulated DLL placeholder | High |
| 09:16:42 | WS-FIN-023 | Synthetic .locked file creation starts | Critical |
| 09:17:10 | WS-FIN-023 | Simulated recovery-interference event | Critical |
| 09:17:46 | WS-FIN-023 | Further synthetic file changes | Critical |
| 09:19:22 | FS-01 | SMB connection from WS-FIN-023 | High |
| 09:20:11 | FS-01 | Synthetic file changes on finance share | Critical |
| 09:21:40 | WS-FIN-023 | Defender-style behavior detection | Critical |
| 09:22:05 | WS-FIN-023 | SOC opens IR-2026-0318-004; isolation requested | Critical |

See `../data/normalized/incident-events.csv` for event-level fields.
