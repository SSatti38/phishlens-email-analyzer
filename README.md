# PhishLens Email Analyzer

Analyze suspicious emails for phishing indicators and risky links or attachments.

## Overview

PhishLens Email Analyzer examines suspicious emails for phishing indicators, including risky links and attachments. It helps users and investigators assess whether a message is trustworthy before acting on it.

## What it does

- Analyzes suspicious emails for phishing indicators
- Highlights risky links and attachments
- Supports safer email triage and investigation

## Status

Initial repository setup. Project source files and usage documentation will be added as the project is published.

## Analyst triage workflow

How I triage a reported suspicious email, in order:

1. **Preserve first** — keep the original message and full headers; do not click links or open attachments on a production machine.
2. **Authentication** — check SPF, DKIM, and DMARC results in the headers. A fail is a signal, not a verdict on its own.
3. **Sender checks** — From vs Reply-To mismatch, display-name spoofing, lookalike sender domain (extra letters, swapped characters, wrong TLD).
4. **Link checks** — hover/extract the real URL, compare the domain against the brand it claims to be, note URL shorteners and newly seen domains.
5. **Attachment checks** — file type vs extension, macros in Office files, archive contents, and hash lookup before any detonation.
6. **Scope** — search the mail gateway for other recipients of the same sender, subject, URL, or hash. One report is rarely one recipient.
7. **Verdict and action** — malicious / suspicious / benign, with the evidence written down. Then: block sender/domain/URL, purge other copies, and escalate immediately if anyone clicked or entered credentials.

### MITRE ATT&CK mapping

| Technique | ID | What it looks like here |
|---|---|---|
| Phishing | T1566 | The message itself, impersonating a trusted sender |
| Spearphishing Link | T1566.002 | Link to a credential-harvesting or download page |
| Spearphishing Attachment | T1566.001 | Malicious attachment, often with macros |
| User Execution | T1204 | The click/open the attacker needs — the point where triage speed matters |

Sample write-up: [investigations/01-phishing-email-triage.md](investigations/01-phishing-email-triage.md) (synthetic lab data).

---

## 🛡️ More projects & skills

Cybersecurity projects, labs & skills — building in public.

- **GitHub:** [@SSatti38](https://github.com/SSatti38)
- **Portfolio:** [ssatti38.github.io/Salahuddin-Satti-Portfolio-IT](https://ssatti38.github.io/Salahuddin-Satti-Portfolio-IT/)
