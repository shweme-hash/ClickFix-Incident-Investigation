# ClickFix-Incident-Investigation
A simulated SOC investigation into a suspected ClickFix social-engineering incident involving user-executed PowerShell activity, suspicious outbound network traffic, and Microsoft Defender detection. Includes incident timeline, evidence register, findings, and incident response recommendations.

# ClickFix Incident Investigation

**Project type:** Blue Team / SOC Incident Response  
**Severity:** High — pending confirmation of compromise  
**Environment:** Synthetic training scenario  
**Status:** Investigation documented; compromise and impact unconfirmed

## Overview
This project documents a simulated investigation into a suspected ClickFix-style social-engineering incident. A user visited a fake human-verification page and followed instructions to open Windows Terminal and execute a command. The supplied scenario records PowerShell activity, unusual outbound network activity, and a Microsoft Defender alert.

**Safety note:** All scenario data is synthetic. No malicious command was executed, and this repository contains no payloads or executable malware.

## Investigation objectives
- Reconstruct the event timeline.
- Identify evidence needed to validate command execution.
- Correlate process, PowerShell, endpoint-detection, browser, and network telemetry.
- Assess possible compromise without overstating what the evidence proves.
- Recommend containment, eradication, recovery, and reporting actions.

## Initial assessment
The sequence is consistent with suspected ClickFix-style social engineering. The available scenario does **not** establish what the command contained, whether a payload executed successfully, whether persistence was created, or whether data or credentials were exposed.

## Repository structure
```text
.
├── README.md
├── Investigation/
│   ├── Incident-Report.md
│   ├── Timeline.md
│   └── Findings.md
├── Evidence/
│   ├── Evidence-Register.md
│   └── Indicators-of-Compromise.md
├── Response/
│   └── Incident-Response-Plan.md
└── Screenshots/
    └── .gitkeep
```

## Key investigation questions
1. What exact command was entered, and was it executed?
2. What process launched PowerShell, and what was its complete command line?
3. Did PowerShell download, decode, write, or execute additional content?
4. What destination did the endpoint contact, and was the connection successful?
5. What did the Defender alert detect, and what action did it take?
6. Was persistence established or were credentials/session tokens exposed?

## Evidence sources to review
- Windows Security Event ID 4688 (if process-creation auditing was enabled)
- PowerShell Operational logs, especially relevant script-block and module logging events if enabled
- Microsoft Defender alert and device timeline
- Browser history and download records
- DNS, proxy, firewall, and endpoint network telemetry
- User interview/statement
- File-system, scheduled-task, service, startup, and other persistence artefacts

## Important limitations
The supplied timeline is an initial scenario summary, not raw forensic evidence. Event IDs, process names, and alert descriptions must be verified against the actual environment. Do not claim malware execution, persistence, credential theft, or data exfiltration unless supporting evidence exists.

## Analyst skills demonstrated
- Alert triage and incident scoping
- Timeline reconstruction
- Windows process and PowerShell log awareness
- Endpoint/network telemetry correlation
- Evidence preservation
- Risk assessment and incident reporting

## Disclaimer
This is an educational, synthetic case study. It does not represent a real victim, endpoint, organisation, or confirmed compromise.
