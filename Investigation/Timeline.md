# Incident Timeline

All times are scenario-provided. The date, time zone, endpoint identifier, and raw event timestamps were not supplied.

| Time | Event | Analyst interpretation |
|---|---|---|
| 08:52 | Website visited | Establish URL, browser, and navigation/referrer history. |
| 08:53 | Fake verification page displayed | Potential social-engineering lure. Preserve page URL and browser artefacts. |
| 08:54 | `WindowsTerminal.exe` started | Identify parent process, user, and process ID. |
| 08:54 | PowerShell started | Obtain full command line and process ancestry. |
| 08:54 | Unusual command-line activity recorded | Highest-priority item: recover exact command from telemetry. |
| 08:55 | Unusual outbound connection | Identify destination, protocol, DNS resolution, and connection outcome. |
| 08:56 | Defender alert | Retrieve alert name, severity, evidence, and response action. |
| 08:58 | User reported incident | Interview user and record their account in their own words. |

## Correlation notes
- Confirm that all timestamps use the same time zone and clock source.
- Correlate process IDs, logon IDs, device identifiers, and network timestamps.
- Distinguish an attempted connection from a successful connection.
- Do not infer that the Defender alert detected the same activity until alert telemetry confirms the relationship.
