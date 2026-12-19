# Windows Endpoint Security Investigation

**Status:** In progress | Personal workstation | December 2026

## Objective
Investigate a Norton 360 credential-access notification involving `MsMpEng.exe` and Microsoft Edge during a reported Microsoft Defender full scan. Validate executable authenticity and assess endpoint security without assuming credential theft or malware infection.

## Alert evidence
Norton Security History records that `MsMpEng.exe` was prevented from accessing saved passwords and was added to an application permission list as blocked. The event descriptions are truncated in the screenshot; the full event details and exact operation remain unverified. The user reported Microsoft Edge as the affected application.

## Investigation and findings
- `Get-CimInstance Win32_Process` returned a Defender process but no executable path or command line. The `WinDefend` service returned a matching process ID and an expected Defender platform path.
- `Get-AuthenticodeSignature` returned Valid, with Microsoft Corporation as signer.
- `sc.exe qprotection WinDefend` reported ANTIMALWARE LIGHT. A SHA-256 fingerprint was collected locally but not compared with an independent reference.
- Defender reported Passive Mode, with Norton 360 for Gamers registered. Defender real-time, behavior and IOAV protections were inactive; tamper protection was enabled. Norton active protection was not independently verified.
- The queried Defender preferences did not explicitly disable the four monitored protections. The queried policy path returned no output.
- The supplied event query returned configuration-change events (5007). These do not establish malicious activity.
- The threat-history query returned no detections before the full scan completed. All three Windows Firewall profiles reported enabled.
- System File Checker reported a pending system repair requiring a restart. DISM ScanHealth was shown in progress; no final result was supplied.

## Assessment
The service association, expected path, valid signature and launch protection support the authenticity of the Defender executable. A benign interaction between security products during scanning is plausible, but the exact credential-access operation has not been verified. Norton history reports a block, but the full event details are unavailable. No credential theft or compromise is established by the available evidence.

## Evidence
- [Norton Security History — relevant events](evidence/00-norton-security-history.png)
- [Process enumeration](evidence/05-process-enumeration.png)
- [Configuration event excerpt](evidence/08-configuration-event.png)
- [Service launch protection](evidence/01-service-protection-integrity.png)
- [Digital signature](evidence/02-digital-signature.png)
- [Service association](evidence/03-service-association.png)
- [Antivirus operating mode](evidence/04-antivirus-operating-mode.png)
- [Defender protection status](evidence/06-protection-firewall.png)
- [Pending system repair](evidence/07-pending-system-repair.png)
- [Firewall profiles](evidence/09-firewall-profiles.png)

## Investigation workflow
```mermaid
flowchart TD
 A[Initial endpoint assessment] --> B[Review antivirus mode and configuration]
 B --> C[Credential access alert during reported scan]
 C --> D[Validate process and service association]
 D --> E[Validate signature and launch protection]
 E --> F[Review Norton history]
 F --> G[Pending scan and integrity validation]
```

## Next steps
Confirm full scan outcome, preserve and review Norton alert details, verify active antivirus protection, restart after scans complete, and recheck system integrity. Any Norton removal or Defender configuration change requires approval. No migration or final remediation is claimed.

## Skills demonstrated
Windows endpoint triage, PowerShell, Authenticode validation, service configuration analysis, event log review, evidence handling and risk assessment.

Evidence prepared for public release is cropped or redacted; originals are retained privately. This is a personal investigation, not an enterprise incident response engagement.
