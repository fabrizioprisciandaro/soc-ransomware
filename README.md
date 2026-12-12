# Ransomware Incident Investigation | SOC Analyst Portfolio

**Independent, original SOC case study** · **Hybrid approach: synthetic telemetry + hands-on analyst workflow**

A fictional incident-response investigation designed and authored as an independent learning project. It is not based on EPICODE labs, client data, or a real security incident.

## Executive scenario
A finance workstation opens a macro-enabled document. Shortly afterward, telemetry shows an unusual Office-to-PowerShell process chain, outbound network activity, synthetic file-impact events, attempted interference with recovery mechanisms, and SMB activity toward a finance file server. The SOC must triage the alert, establish scope, preserve evidence, recommend containment, and document recovery priorities.

**Training safety:** all telemetry is synthetic. No ransomware, encryption routine, exploit, malicious macro, payload, or live command-and-control infrastructure is included. `198.51.100.27` is a documentation-only TEST-NET address. File-change and recovery-interference records are pre-generated training events.

## Case study
- [Full incident investigation](case-study/incident-investigation.md)
- [Incident timeline](case-study/incident-timeline.md)
- [Evidence assessment](case-study/evidence-assessment.md)
- [Response and recovery plan](case-study/response-recovery-plan.md)

## Data
- `data/raw/synthetic-telemetry.jsonl` — event-by-event source dataset.
- `data/normalized/incident-events.csv` — normalized event table.
- `data/normalized/ioc-register.csv` — contextual indicator register.

## Detection engineering
- Sigma: [Office spawning encoded PowerShell](detection/sigma/office-spawns-encoded-powershell.yml)
- Sigma: [Ransomware-like file impact](detection/sigma/suspicious-mass-file-rename.yml)
- Splunk SPL: [Process ancestry hunt](detection/splunk/process-chain-hunt.spl)
- KQL: [Process and file activity hunt](detection/kql/defender-hunting.kql)

These are illustrative starter detections. They require tuning and validation against a real organization's telemetry schema and false-positive baseline.

## Hands-on lab
See [Lab guide](lab/README.md). The exercise uses supplied synthetic data and optional safe log-review steps. It does not require executing malware or destructive commands.

## Professional deliverables
- [PDF incident report](reports/SOC-Ransomware-Incident-Report.pdf)
- [Analyst methodology](reports/analyst-methodology.md)
- [Incident handling checklist](reports/incident-handling-checklist.md)

## Skills demonstrated
SOC alert triage · Windows event analysis · Sysmon concepts · Process-tree analysis · Network telemetry correlation · IOC validation · MITRE ATT&CK mapping · Incident severity assessment · Containment planning · Detection engineering · Incident reporting.

## MITRE ATT&CK mapping (hypothesis-led)
Potentially relevant behaviors include User Execution (T1204.002), PowerShell (T1059.001), System Binary Proxy Execution (T1218), Data Encrypted for Impact (T1486) and Inhibit System Recovery (T1490). These are scenario mappings, not claims that a real adversary or real encryption was observed.

## Disclaimer
This is a fictional, educational scenario with synthetic telemetry. It does not represent a production SOC engagement, real breach, confirmed malware sample, or executed containment. All names, users, hostnames, timestamps and internal IPs are fictional.


## Reports

- `reports/01-incident-report.pdf` — executive incident report with reconstructed synthetic evidence views.
- `reports/02-technical-investigation.pdf` — technical investigation, query walkthroughs and detection reasoning.

**Evidence-view note:** PDF panels are reconstructed from the synthetic dataset. They are not screenshots captured from live SIEM/EDR products.
