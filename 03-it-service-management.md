← [Back to overview](./README.md)

# IT Service Management & Asset Governance

**Type:** Process design, service management, asset accountability | **Delivered:** February 2025 – December 2025

## Problem

There was no formal way to raise, track, or close an IT issue — support requests arrived by word of mouth or email, nothing was logged centrally, and there was no way to see what had actually been done over a week or a term. Equipment was handed out informally with no accountability trail, there was no asset register, and a backlog of genuinely end-of-life hardware had never been formally written off.

## Investigation

Before picking a platform, I compared options rather than defaulting to whatever was free or familiar — researching Freshdesk pricing (roughly R266/year) as a baseline point of comparison before settling on a helpdesk system.

## Decisions

- Implement Spiceworks as the school's formal ticketing platform, rather than continuing with informal request handling.
- Introduce a signed device loan agreement for any equipment issued outside normal use, rather than continuing informal handouts.
- Run a formal, justified write-off audit for end-of-life hardware instead of letting it sit unaccounted for.

## Technical work

- **Spiceworks rollout** (February 2025): implemented as the school's IT helpdesk system, with staff training delivered alongside it and a self-authored IT Helpdesk User Guide to support adoption.
- **Documented ticket growth**, tracked with dated evidence rather than a single end-of-year claim:

  | Date | Evidence | Figure |
  |---|---|---|
  | 8 May 2025 | Dashboard screenshot | 7 tickets logged |
  | 25 August 2025 | Written report | 40+ tickets closed, zero backlog |
  | 11 December 2025 | Ticket list screenshot | IDs visible up to #52 |
  | Year-end | Written report | "100+" tickets closed (cumulative) |

  *The "100+" figure is the report's own year-end claim; screenshot evidence confirms ticket numbering into the 50s. Some issues were resolved and logged on staff's behalf even when not formally raised, which is a plausible source of the gap — worth a quick export to confirm precisely if it comes up.*

- **Ticket categories** spanned SA-SAMS/EdusolSAMS connectivity, network and internet faults, printer failures, interactive whiteboard issues, hardware faults, Microsoft licensing and account access, AV/sound setup, and equipment relocation requests — a genuinely broad second-line support surface, not a narrow one.
- **Asset register:** maintained a serialised equipment inventory (e.g. tracked keyboard stock by individual serial number) as part of a broader equipment-tracking effort started in the first week on the job.
- **Formal write-off audit:** identified and justified 25 desktop towers, 20 keyboards, and 7 mice for disposal (Intel Pentium Dual Core, 2GB RAM, 500GB HDD, Windows 7/Vista), with a written justification — unable to run modern Office, no available security updates — and an estimated per-unit resale value, prepared for governing-body sign-off.
- **Loan accountability:** introduced a signed device loan agreement template capturing asset ID, specification, handover condition, and signatures, moving equipment issuance from informal to auditable.
- **Support volume:** 120+ hours of logged on-site support in Term 4 (September–December 2025) alone.

## Constraints

Standing up a system is not the same as changing behaviour: even after Spiceworks was live and staff had been trained, adoption of formal ticket logging remained inconsistent through the year — a process-and-culture problem that had to be actively managed rather than one that resolved itself once the tool existed.

## Outcome

| | |
|---|---|
| Ticketing platform | Spiceworks, live from Feb 2025 |
| Ticket volume | 7 → 40+ (zero backlog) → 100+ (year-end, see note above) |
| On-site support hours | 120+ (Term 4 alone) |
| Equipment formally written off | 25 towers, 20 keyboards, 7 mice |
| Asset accountability process | Signed loan agreements introduced |

## Lessons

A ticketing system is infrastructure, not a finish line — the harder and more valuable work was getting people to actually use it, and being honest when a self-reported total (100+) couldn't be fully reconciled against the underlying ticket data rather than just repeating the bigger number.

---

← [Back to overview](./README.md)
