# Severity Matrix

Pick the **highest** level that matches. If you're unsure between two levels, choose the higher one: it's cheap to downgrade and expensive to under-react.

| | SEV1: Critical | SEV2: Major | SEV3: Minor | SEV4: Low |
|---|---|---|---|---|
| **Customer impact** | Core product unusable for most customers, or data loss / security breach | Core feature broken or badly degraded for many customers; workaround is painful | Non-core feature broken, or core feature degraded for a few customers; workaround exists | Cosmetic, internal-only, or a single customer with an easy workaround |
| **Examples** | [Login down for everyone]; [payments failing]; [customer data exposed] | [Checkout slow > 10s]; [emails not sending]; [one region down] | [Export to CSV failing]; [search results stale] | [Typo on settings page]; [internal dashboard broken] |
| **Declare it?** | Yes, immediately | Yes, immediately | Yes, in working hours | No, raise a normal ticket |
| **Who is paged** | On-call engineer + Incident Commander + eng lead | On-call engineer + Incident Commander | On-call engineer (working hours) | Nobody: goes to backlog |
| **Acknowledge within** | 5 min | 15 min | 1 working hour | Next sprint planning |
| **Internal update cadence** | Every 30 min | Every 60 min | At start and resolution | n/a |
| **Customer comms** | Status page within 15 min, updates every 30-60 min | Status page within 30 min if customers notice | Only if customers ask | No |
| **Exec / leadership told** | Within 30 min | At resolution (summary) | No | No |
| **Postmortem** | Required, meeting within 5 working days | Required, meeting within 5 working days | Written summary only (template sections 1-4) | No |

## Security and data incidents

Anything involving possible unauthorised access, leaked credentials or exposed personal data starts at **SEV1** until proven otherwise. Bring in [security contact] immediately. Keep details out of public channels. Check whether you have regulatory reporting duties (for example, UK GDPR has a 72-hour window for reportable personal data breaches) and involve whoever owns that decision in your organisation.

## Upgrading and downgrading

- The Incident Commander can change the severity at any time. Announce it in the incident channel with the reason.
- Upgrade if impact spreads, a mitigation fails, or the incident has run for 2x the acknowledge target with no clear path.
- Downgrade once the main impact is mitigated, even if the root cause isn't fixed yet.

## Your systems (fill in)

| System / feature | Default severity if fully down | Owner team | Dashboard / alert link |
|---|---|---|---|
| [Login / auth] | SEV1 | [ ] | [ ] |
| [Payments] | SEV1 | [ ] | [ ] |
| [Core workflow] | SEV1 | [ ] | [ ] |
| [Notifications] | SEV2 | [ ] | [ ] |
| [Reporting / exports] | SEV3 | [ ] | [ ] |
| [Admin tools] | SEV3 | [ ] | [ ] |
