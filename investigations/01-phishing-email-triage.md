# Investigation 01 — Phishing email triage (synthetic lab data)

> All names, domains, and indicators below are invented for training. No real employer or user data.

## Alert
A user reports an email: "Your mailbox storage is full — verify now or lose access," apparently from the IT helpdesk, with a "Verify" button.

## Evidence
- Display name: `IT Helpdesk`
- From: `helpdesk@secure-mail-verify[.]example`
- Reply-To: a different domain than From
- Authentication: SPF fail, DKIM none, DMARC fail
- Button URL: `hxxps://secure-mail-verify[.]example/login` — not the organisation's real portal domain
- No attachment
- Urgency + threat of account loss, asking for credentials

## Analysis
1. Authentication fails on all three checks, and the sender domain is a lookalike-style domain, not the organisation's.
2. The link goes to a credential page on that same untrusted domain — classic credential harvesting.
3. Gateway search for the sender domain and URL found the same message delivered to 14 other mailboxes (synthetic figure). No click evidence in proxy logs at time of triage.

## MITRE ATT&CK
- Phishing — T1566
- Spearphishing Link — T1566.002

## Verdict
**Malicious — credential phishing.** Confidence high: authentication failure + lookalike domain + credential page + bulk delivery.

## Actions
1. Block sender domain and URL at the mail gateway and proxy.
2. Purge all delivered copies from mailboxes.
3. Notify recipients who received it; ask anyone who clicked to report immediately for password reset and session revocation.
4. Record defanged IOCs in the ticket; add the domain to the watchlist for lookalike variants.

## What I would do next
- Hunt 30 days back for sibling domains and the same subject line.
- Check whether any account showed a successful login from an unusual location after delivery time.
- Feed the example (sanitised) into user awareness material: urgency + credential request + wrong domain.
