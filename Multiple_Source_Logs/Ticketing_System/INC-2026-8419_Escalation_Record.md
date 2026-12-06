# SOC Incident Ticket: INC-2026-8419 (L1 -> L2 Escalation)

- **Ticket ID:** INC-2026-8419
- **Status:** Escalated to Tier-2 (`SOC-Tier2-Incident-Response`)
- **Priority:** P1 - Critical
- **Raised By (L1):** Kiran Verma (`SOC-L1-04`) at `2026-11-19T10:22:00Z`
- **Escalated At:** `2026-11-19T10:28:15Z`
- **Affected Host:** `WKSTN-FIN-09` (`10.50.10.34`)
- **Affected User:** `meera.rao@example.com`

## Triggered SIEM Alerts
1. `ALT-9011` (MEDIUM) — DMARC Alignment Failure Delivered Under `p=none` Policy (`email_gateway.log`)
2. `ALT-9014` (HIGH) — Installer Process Spawned Script Interpreter on Finance Host (`edr.log`)
3. `ALT-9018` (HIGH) — DLP Policy Violation: Restricted M&A Archive Staged (`dlp.log`)
4. `ALT-9022` (CRITICAL) — Unapproved Outbound FTP File Transfer to External IP (`ftp.log` / `firewall.log`)

## L1 Escalation Handoff Note
Initial triage confirms a suspicious email impersonating `cfo-office@example.com` reached `meera.rao@example.com` at `10:12:04Z`, followed by an HTTPS download, EDR process anomaly, DLP policy alert on confidential M&A data, and outbound FTP transfer to `203.0.113.142`. Escalating to Tier-2 for full root-cause investigation, cross-log correlation, and containment.

## Tier-2 Investigation Tasks
1. **Email & Authentication Protocol Audit:** Analyze `email_gateway.log` and `Logs/phishing_artifact.eml` to explain the SPF/DKIM/DMARC outcomes and `Reply-To` discrepancy.
2. **HTTPS Proxy Investigation:** Trace the phishing click, decode the Base64 URL parameter, and identify the downloaded installer and C2 heartbeat in `https.log`.
3. **EDR & DLP Correlation:** Map the execution chain in `edr.log` and confirm the sensitive file classification in `dlp.log`.
4. **FTP & Firewall Reconciliation:** Verify the external destination IP, FTP session commands, passive data port, and exact exfiltrated byte count across `ftp.log` and `firewall.log`.
5. **Containment & Remediation:** Document all IOCs and list immediate endpoint, network, and DNS authentication remediation steps.
