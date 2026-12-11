# Go / No-Go Checklist

**Release:** [name / version] · **Level:** Low / Medium / High · **Release owner:** [name] · **Date/time:** [ ]

Anyone involved can call **no-go**. A no-go is cheap. A bad release isn't.

## A. Every release (Low and above)

- [ ] All automated tests pass on the exact build being released
- [ ] Code reviewed and approved
- [ ] The change does what the ticket asked (someone other than the author has checked)
- [ ] No unexpected changes in the diff (config, secrets, debug code, unrelated files)
- [ ] Monitoring and alerts exist for the area being changed
- [ ] Someone who can roll back is available for the next [60] minutes

## Decision

**GO / NO-GO** · Decided by: [ ] · Time: [ ]

---

*The full checklist (Medium and High risk sections, sign-off table) is in the [Release Readiness Kit](https://littleusefulstudio.gumroad.com).*
