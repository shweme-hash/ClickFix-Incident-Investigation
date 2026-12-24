# Incident Response Plan

## 1. Escalation
- Notify the SOC lead and incident-response function.
- Record incident ID, reporter, affected user/device, and detection source.
- Preserve the original alert and associated telemetry.

## 2. Evidence preservation
- Preserve relevant endpoint, PowerShell, browser, Defender, identity, DNS, proxy, and firewall records.
- Record timestamps and time zones.
- Maintain an evidence register and chain of custody.
- Avoid unnecessary interaction with the suspected endpoint.

## 3. Scope and triage
- Identify the endpoint, logged-on user, and related accounts.
- Recover the exact command and build the process tree.
- Determine whether PowerShell spawned child processes, wrote files, or initiated network activity.
- Correlate the Defender alert with process and network telemetry.
- Check for similar activity on other endpoints.

## 4. Containment
If the evidence and organisational policy justify it, isolate the affected endpoint using approved EDR/network controls. Coordinate with the incident commander and consider operational impact. Do not power off or wipe the device unless the response procedure directs it.

## 5. Eradication and recovery
- Remove confirmed malicious artefacts using approved procedures.
- Investigate and remove confirmed persistence.
- Rebuild/reimage if required by policy and incident scope.
- Patch relevant weaknesses and restore from trusted sources.
- Validate endpoint health before reconnecting it.

## 6. Credential and session assessment
- Determine whether credentials or browser sessions may have been exposed.
- Revoke sessions and reset credentials where evidence and policy warrant it.
- Review authentication logs for suspicious activity.
- Apply MFA and conditional-access controls where available.

## 7. Reporting and lessons learned
- Document facts separately from hypotheses.
- Record containment decisions, approvals, and timestamps.
- Explain user impact and confirmed data exposure, if any.
- Provide user awareness guidance about fake verification prompts and instructions to paste commands.
- Identify detection and logging improvements.

## Closure criteria
Close only when scope is understood, required remediation is complete, monitoring is in place, evidence is retained, and the incident owner approves closure.
