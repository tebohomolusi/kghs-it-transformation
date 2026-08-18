← [Back to overview](./README.md)

# Business Fibre & Network Modernisation

**Type:** Infrastructure design, vendor evaluation, financial analysis | **Status:** Proposal completed (November 2025) — implementation pending

## Problem

Kimberley Girls' High School was running on fragmented, consumer-grade DSL infrastructure: multiple unmanaged routers causing instability, no centralised network point, weak Wi-Fi coverage in several areas, and no backbone capable of reliably supporting CCTV, SA-SAMS, Microsoft 365, and classroom technology at the same time. Day to day, this meant repeated fault logging with Telkom and Openserve for slow internet, line drops, and DSL failures — compounded by an administrative snag where the account itself was still registered under a predecessor's name, complicating every escalation.

The obvious fix — "get faster internet" — wasn't good enough on its own. The school needed a solution that would hold up on price, support, and contract terms for years, not just on a speed test.

## Investigation

I evaluated seven internet service providers, weighing confirmed local coverage against options that would need on-site verification: Vox, Telkom Business, WIRUlink, Afrihost, Webafrica, Cool Ideas, and Axxess. Each was assessed against six criteria I set for the evaluation:

- Contract flexibility
- SLA strength and response times
- Price stability over a multi-year horizon
- Backbone reliability and congestion history
- Availability of local support
- Ability to scale as school needs grow (CCTV, labs, smart boards)

For each provider I documented confirmed coverage, monthly cost, speed, contract length, and installation terms, then built a five-year total-cost-of-ownership comparison across all seven. The analysis wasn't a price comparison alone — providers were weighed against operational risk, supportability, and contract exposure as well as five-year cost, and the recommendation followed from all four together, not price in isolation.

## Decisions

The lowest-priced option, Cool Ideas (~R1,404/month, best price-to-performance on paper), was **not** recommended. It had no local Kimberley office, meaning any outage would route through a remote call centre that would then coordinate with a local technician — a "man-in-the-middle" support chain I assessed as an unacceptable risk for a school that can't afford extended downtime.

I also ruled out Telkom Business despite its existing local presence, because of the contract terms: a 60-month lock-in against a 12-month alternative, at a higher monthly cost.

The recommendation: **Vox Business Fibre** — 200/200Mbps symmetrical bandwidth, a business-grade SLA, 24/7/365 support, a local Kimberley office, free installation, and a 12-month contract that kept the school's options open.

## Technical work

- Diagnosed the network topology problem underlying the connectivity issues, not just the symptom.
- Built a comparative provider matrix and a five-year TCO model across seven vendors.
- Designed a network redesign to accompany the ISP switch: Fibre Line → Main Business Router → Core Managed Switch → Labs / Classrooms / Admin, replacing the ad hoc router setup with a single managed topology.
- Produced a network diagram to accompany the proposal.
- Costed the internal upgrade required to support the new service: a proper network cabinet, a core managed switch, centralised Wi-Fi access points, and structured cabling.
- Delivered the proposal formally, in writing, to the school's Finance Officer, with the reasoning for rejecting the cheaper option spelled out explicitly rather than left implicit.

## Constraints

The existing ITEC contract meant some on-site network equipment was rented rather than owned by the school, which limited what could be implemented immediately — firewall deployment, in particular — without first resolving that contractual question. A real constraint the proposal had to be designed around, not one it could ignore.

## Outcome

| | |
|---|---|
| Recommended provider | Vox Business Fibre |
| Monthly cost | R2,159 (incl. VAT) |
| Speed | 200/200Mbps symmetrical |
| Contract | 12 months (vs. 60-month alternative) |
| Annual saving vs. Telkom Business | R8,400 |
| 5-year saving vs. Telkom Business | R44,400 |
| One-time internal network upgrade | ~R20,000 (proposed) |

*As of the most recent report, this proposal was complete and awaiting sign-off — not yet implemented.*

## Lessons

The cheapest number on a comparison table isn't the same as the lowest-risk decision. Being able to explain, in writing, exactly why a cheaper option was turned down — and having the analysis to back it up — is what made this a credible business case rather than just a preference.

---

← [Back to overview](./README.md)
