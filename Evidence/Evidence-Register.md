# Evidence Register

Use this register to track collection. Replace placeholders only with verified values. Preserve original evidence and work from copies.

| ID | Evidence source | Purpose | Status |
|---|---|---|---|
| E-01 | Windows Security log — Event ID 4688 | Process creation, parent/child relationship, command line if auditing captured it | Required |
| E-02 | PowerShell Operational log | Script-block/module activity where logging was enabled | Required |
| E-03 | Defender alert and device timeline | Detection details, process tree, file/network indicators, remediation action | Required |
| E-04 | Browser history/cache/download records | Visited URL, redirects, downloaded content | Required |
| E-05 | DNS/proxy/firewall/network records | Destination, domain, IP, protocol, bytes, connection result | Required |
| E-06 | User statement | What the user saw, clicked, copied, and executed | Required |
| E-07 | File-system and persistence artefacts | New files, scheduled tasks, services, startup entries, Run keys | Required |
| E-08 | Identity/authentication logs | Suspicious sign-ins, token/session activity, credential exposure indicators | As applicable |

## Collection and handling
For each item, record:
- Collector and collection time (with time zone)
- Source device/account and acquisition method
- Original file name and secure storage location
- Hash (for exported files where appropriate)
- Any transfer, access, or analysis performed

Do not modify the original endpoint or logs unnecessarily. Follow organisational evidence-handling and privacy procedures.
