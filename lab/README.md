# Hybrid SOC Lab Guide — Safe Ransomware Investigation

## Goal
Practice a complete analyst workflow using the supplied synthetic telemetry, then optionally repeat selected analysis concepts in an isolated Windows lab with benign test data.

## Safety boundary
Do not download or execute ransomware. Do not run destructive recovery commands, malicious macros, exploit code or payloads. The repository provides no malware sample or encryption script. All impact events are pre-generated synthetic records.

## Part A — Analyze the supplied dataset
1. Open `../data/normalized/incident-events.csv` in a spreadsheet or import it into your preferred analysis tool.
2. Sort by timestamp and identify the first suspicious process relationship.
3. Group events by host and source.
4. Build a timeline for `WS-FIN-023` and `FS-01`.
5. Identify the point where the incident becomes a potential shared-resource event.
6. Complete the evidence assessment using `../case-study/evidence-assessment.md`.
7. Write a severity rationale and list the top five unanswered questions.

## Part B — Optional hands-on Windows telemetry familiarization
Use a disposable Windows 10/11 VM with no production credentials, shared folders or bridged access to sensitive networks.
- Install Sysmon from Microsoft's official Sysinternals distribution and use a reputable baseline configuration.
- Review existing Windows Security and Sysmon events in Event Viewer.
- Use harmless administrative activity (opening Notepad, creating and renaming a few dummy text files) to learn process and file-event fields.
- Compare parent process, process image, command line, user, timestamp and file path fields.
- Do not attempt to reproduce ransomware behavior or disable recovery/security controls.

## Part C — Detection engineering
1. Read the Sigma rules and explain their detection logic.
2. Identify likely false positives and propose tuning conditions.
3. Run the SPL/KQL only in a lab SIEM or adapt the query syntax to your schema.
4. Document test cases and expected results before enabling any alert.

## Deliverables
- Completed timeline.
- Evidence register with confidence and caveats.
- Severity assessment.
- Containment and recovery plan.
- Detection tuning notes.
- Short incident closure summary.

## Suggested self-assessment
- Can you distinguish direct observations from hypotheses?
- Can you explain why Office-to-PowerShell is suspicious but not conclusive alone?
- Can you identify the limitations of a TEST-NET indicator?
- Can you explain why file-share access increases incident scope?
- Can you justify containment while preserving evidence?
