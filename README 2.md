# Tazki Pay: IT Project Management Plan

A complete project plan for a mobile app that calculates Zakat and lets users pay it to verified charities in Saudi Arabia.

[**View the presentation**](Presentation.pdf)

> **Scope:** this is a planning project. It covers requirements, scope, schedule, cost, quality and risk. The app itself was not built.

## Summary

| | |
|---|---|
| **Product** | Bilingual (Arabic and English) app for iOS and Android |
| **Schedule** | 6 months, 15 January to 15 July 2027 |
| **Work** | 4 phases, 14 work packages, 4 milestones |
| **Critical path** | 8 activities, 130 working days |
| **Estimated cost** | SAR 310,580.05 |
| **Risks** | 19 risk sources in 4 categories |

## My Role

This was a team project of four students for the Introduction to IT Project Management course (IT423) at King Saud University. In the final phase I prepared the **Risk Breakdown Structure**.

**Team:** Juri Alanazi (leader), Tala Alqahtani, Shatha Bin Mana, Najla Alhusaini

## The Problem

Zakat is hard to calculate by hand across different types of assets. Finding a reliable charity, paying it and keeping the receipts usually happen in separate places. Tazki Pay brings these steps into one app.

## Risk Breakdown Structure

The risks are grouped by source, so the team can see where problems may come from. Examples are dependence on the payment gateway, incorrect Zakat amounts and delays on the critical path. Rating their probability and impact would be the next step.

![Risk breakdown structure with 19 risk sources in four categories](risk_breakdown.png)

## Scope

The work was broken down from the top into four phases: analysis, design, development and testing. The plan defines 10 functional and 5 non-functional requirements, along with acceptance criteria and a change control process.

![Work breakdown structure with 14 work packages](wbs.png)

## Schedule

![Schedule of the four phases and their milestones](schedule.png)

The critical path runs through requirements, interface design, the backend, payment and testing. A delay in any of these activities moves the final delivery date.

![Network diagram with the critical path highlighted](critical_path.png)

## Cost

Bottom-up estimate, based on Saudi salary guides and vendor prices from November 2026.

| Item | Cost (SAR) |
|---|---:|
| Development (13 roles, 16.65 staff-months) | 283,200.00 |
| Software tools | 4,258.05 |
| Hardware | 23,122.00 |
| **Total** | **310,580.05** |

## Quality Targets

| Attribute | Target |
|---|---|
| Security | Login required for all protected functions; no card details stored |
| Usability | At most 6 steps from calculation to payment |
| Compatibility | All core test cases pass on both iOS and Android |
| Performance | Zakat result shown within 2 seconds |
| Reliability | All approved calculation cases correct; no confirmed payment missing |

## Tools

**Used for planning:** Project Plan 365, Draw.io, Microsoft Office

**Proposed for the app:** Flutter, Supabase, PostgreSQL, Moyasar, Firebase Cloud Messaging
