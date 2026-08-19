# Kimberley Girls' High School — IT Transformation

**Role:** ICT Specialist | **Period:** November 2024 – January 2026 | **Scope:** Sole on-site technical resource

In November 2024, I stepped into an environment with no predecessor documentation, no formal ticketing system, a flat two-segment network running on consumer-grade DSL routers, and 8 active Microsoft licences for a school of several hundred students and dozens of staff. There was no IT department to join — just the problems, and me.

Fourteen months later, the school was running Microsoft 365 A3 across 400 student and 10 faculty licences, a documented and centrally-tracked helpdesk process, a fully costed fibre migration proposal ready for sign-off, and a paper trail of phased, cost-justified technology roadmaps in place of reactive fixes.

This repository documents how that happened.

---

## The short version

Individually, the work looks like ordinary school IT: fix a projector, license a laptop, patch a switch, log a ticket. Looked at together, a different pattern shows up — one that repeats across three independent projects produced roughly six months apart:

**Diagnose the actual problem → compare real options with real numbers → recommend and cost a solution → get it signed off → phase the implementation.**

That pattern held from a December 2024 IT strategy report, through a July 2025 equipment roadmap, to a November 2025 business fibre proposal that compared seven ISPs on a five-year total-cost-of-ownership basis — and explicitly turned down the cheapest option because it carried a support risk the analysis didn't like. That's the throughline this repository is built around: not "I fixed things," but "I built the structure that made fixing things sustainable."

## Outcomes

| | |
|---|---|
| Microsoft licences | 8 → 400 student + 10 faculty A3 (formal CSP quote) |
| Helpdesk tickets | 7 (May 2025) → 40+ (Aug 2025, zero backlog) → 100+\* (year-end) |
| Fibre migration savings | R8,880/year, R44,400 over 5 years vs. incumbent provider |
| On-site support logged | 120+ hours in a single term |
| Strategic planning documents authored | 3 independent, dated, phased roadmaps |
| Equipment write-off audit | 25 desktop towers, 20 keyboards, 7 mice, formally justified |

*\*Ticket-ID evidence directly confirms numbering into the 50s; the 100+ figure is the year-end written report's own claim — see [IT Service Management](./03-it-service-management.md) for the full note.*

## Projects

- **[Business Fibre & Network Modernisation](./01-business-fibre-network-modernisation.md)** — A seven-provider vendor comparison, five-year TCO model, and network redesign that replaced a fragmented DSL setup with a costed, business-grade proposal.
- **[Microsoft 365, Identity & Endpoint Management](./02-microsoft365-identity-endpoint-management.md)** — Domain migration, licensing scaled from 8 to 410 licences (400 student + 10 faculty), MFA rollout, and hands-on Intune compliance-policy administration.
- **[IT Service Management](./03-it-service-management.md)** — Standing up a helpdesk system from nothing, plus the asset-governance processes (loan agreements, write-off audits) that came with it.
- **[Classroom & Education Technology](./04-classroom-education-technology.md)** — Diagnosing recurring AV failures, running structured pilots before purchasing, and scoping a digital-learning rollout against a real budget.

## Skills demonstrated

`Microsoft 365 Administration` `Microsoft Intune` `Entra ID` `Network Design & Troubleshooting` `Vendor Evaluation & TCO Analysis` `IT Service Management` `Asset Governance` `Technical Documentation` `Stakeholder Communication` `Education Technology`

## Technical environment

- Microsoft 365 Administration (licensing, tenant, domain migration)
- Microsoft Entra ID
- Microsoft Intune (device compliance policies)
- Windows 10 / Windows 11
- Network troubleshooting (DSL, ISP fault escalation)
- Network design & VLAN planning
- Spiceworks ITSM
- Hardware & endpoint deployment
- Classroom AV & education technology
- Vendor management & technology procurement

## A note on how this repository is built

Every figure and claim across these pages is drawn from dated reports, proposals, vendor quotes, and screenshots produced during the role. Where a number could be read two ways — for example, ticket totals that differ slightly between a written report and the underlying system — I've said so rather than picking the more flattering figure. Some detail has been generalised or removed where it would otherwise identify staff, students, or expose account-level information; nothing has been added that isn't backed by a real document.

---

*More about me: [tebohomolusi.github.io](https://tebohomolusi.github.io)*
