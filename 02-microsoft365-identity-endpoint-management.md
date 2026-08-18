← [Back to overview](./README.md)

# Microsoft 365, Identity & Endpoint Management

**Type:** Cloud identity, licensing, endpoint administration | **Delivered:** January 2025 – August 2025

## Problem

When I arrived, the school had 8 active Microsoft licences in total, running on a legacy `org.za` email domain with no multi-factor authentication and no endpoint management in place. Staffroom machines were running unlicensed or insecure software — Open Shell, WPS Office — in place of a properly licensed suite, and Windows 10's end-of-support date (October 2025) was still ten months away but already unaddressed.

## Investigation

I flagged the unlicensed-software situation as a security risk early on, alongside the approaching Windows 10 deadline — both identified well ahead of becoming urgent rather than reactively. On licensing specifically, I compared vendor quotes rather than accepting the first offer: MH Office quoted R34,000 for additional Microsoft licences; I brought in Scadco as a second quote, who matched the price and additionally offered free AI-skills training for teaching staff as part of the arrangement — a better outcome on both cost and value than the original quote.

## Decisions

- Migrate the school's email domain from the legacy `org.za` to `kghs.co.za`, rather than continuing to run on an expiring domain.
- Move from partial, ad hoc licensing to a full Microsoft 365 A3 Education suite rather than continuing to patch licence gaps as they appeared.
- Roll out MFA on administrator accounts as a baseline security control before broader endpoint policy work.
- Adopt Intune for device compliance rather than managing endpoint security manually across every machine.

## Technical work

- **Domain & mailbox migration:** migrated staff email accounts to Microsoft 365 and transitioned the domain from `org.za` to `kghs.co.za`.
- **Licensing rollout**, tracked against a real vendor quote rather than an estimate: 8 licences (Jan 2025) → 50+ assigned to staff/staffroom computers as an interim stage (Aug 2025) → a formal CSP quote for 400 student A3 licences (free under the education benefit) + 10 faculty A3 licences, confirmed and costed at R12,705.09 incl. VAT / R920.66 per month. 37 staff and educator accounts were provisioned as part of the rollout.
- **MFA:** configured two-factor authentication for administrator accounts.
- **Security planning:** drafted a broader M365 security-hardening checklist — security-defaults review, Intune enrolment, role-based licence distribution, and staff phishing-awareness training.
- **Staff enablement:** delivered onboarding/training sessions and produced a plain-language onboarding guide for non-technical staff, covering first login, the Microsoft Authenticator app, and password setup — because a licence rollout only works if the people using it can actually get in.
- **Endpoint management (Intune):** enrolment was first scoped as a plan in December 2024/January 2025. By August 2025, I was administering the console directly — configuring a Windows 10/11 device compliance policy inside the KGHS Intune tenant under Endpoint Security. That's the difference between planning endpoint management and doing it.

## Constraints

Licensing decisions had to work within a real, limited school budget — every vendor quote was negotiated rather than accepted at face value, and the phased rollout (8 → 50+ → 410) reflects budget and procurement timing constraints, not a lack of urgency.

## Outcome

| | |
|---|---|
| Microsoft licences | 8 → 400 student + 10 faculty A3 (confirmed CSP quote) |
| Staff/educator accounts provisioned | 37 |
| Domain | Migrated `org.za` → `kghs.co.za` |
| MFA | Enabled on administrator accounts |
| Intune | Hands-on device compliance policy administration (confirmed, Aug 2025) |
| Licence cost negotiation | Matched a R34,000 competing quote, plus secured free staff AI-skills training |

## Lessons

Identifying a risk early (unlicensed software, an approaching end-of-support date) is only useful if it turns into a funded, executed plan — the value was in the follow-through, not the initial observation. And endpoint tooling is only as good as the documentation around it: the onboarding guide mattered as much to the rollout's success as the Intune policy itself.

---

← [Back to overview](./README.md)
