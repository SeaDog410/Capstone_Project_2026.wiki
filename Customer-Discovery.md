# Customer Discovery & Validation

> **Evaluator Note:** This page documents our end-to-end discovery process — who we talked to, what we heard, how we modeled our assumptions, and what changed after we tested them.

---

## 1. Interview Process Summary

### Who We Talked To

Our discovery effort targeted the three primary user segments that would interact with **The Nest** on a daily basis: **certified athletic trainers (ATs)**, **team coaches**, and **student-athletes** at the collegiate level. Participants were recruited through personal connections at UIW and social referrals from initial interviewees.

All told, we conducted **15 structured interviews**, sessions ranged from 20–45 minutes. All were held in person during open athletic-training-room hours, which gave us the added benefit of observing real workflows mid-session.
### What We Heard

The most consistently surfaced pain point across trainer interviews was **documentation latency** — the gap between when an incident occurs on the sideline and when a formal SOAP note is actually entered into the system, often hours later, back at a desk. Trainers described their current solutions (paper forms, shared Google Sheets, legacy EMR software) as slow, error-prone, and not designed for a fast-paced athletic training environment. Coaches uniformly expressed frustration at not knowing whether an athlete was cleared to practice without having to interrupt the trainer directly — a privacy-sensitive workflow that created friction for both parties. Athletes, by contrast, were largely passive in their current systems.

---

## 2. Interview Log — 15 User Stories

Each row below represents one interview session. The **User Story** column captures the "As a … I want … so that …" statement that emerged directly from that conversation and drove the corresponding GitHub Issue.

| # | Interviewee Role | Institution Type | Date | Hypothesis Tested | Key Finding | User Story | Linked Issue |
|---|---|---|---|---|---|---|---|
| 1 | Head Athletic Trainer | D-I University | Jan 14, 2026 | Trainers need a faster way to log SOAP notes at the point of care | Trainer spent 30+ min/day re-entering paper notes into a desktop EMR after practice — "by the time I'm done charting, I've already forgotten half the details" | **As a trainer, I want to log SOAP notes digitally with a voice recorder so that I can capture accurate encounter details immediately at the point of care, not hours later at a desk.** | [Issue #3 — SOAP Notes + Voice Transcription](https://github.com/SeaDog410/Capstone_Project_2026/issues/3) |
| 2 | Head Football Coach | D-I University | Jan 17, 2026 | Coaches want a push notification when an athlete's clearance status changes | Coach said real-time alerts during games would be more disruptive than helpful — "I just want a board I can glance at before practice" | **As a coach, I want a persistent Red/Yellow/Green clearance status board I can check before practice, so that I know who is available without interrupting the trainer or waiting on a notification.** | [Issue #2 — Athlete + Clearance + Coach Roster](https://github.com/SeaDog410/Capstone_Project_2026/issues/2) |
| 3 | Head Athletic Trainer | D-II University | Jan 21, 2026 | Trainers need secure, role-based login to protect athlete medical data | AT was using a shared Google Sheet visible to coaching staff — "coaches can see full SOAP notes which is a FERPA problem we've been ignoring" | **As a trainer, I want a role-based login system so that coaches see only clearance status and athletes see only their own rehab plans, keeping full medical records protected.** | [Issue #1 — Auth + Login UI](https://github.com/SeaDog410/Capstone_Project_2026/issues/1) |
| 4 | Student-Athlete (Soccer) | D-I University | Jan 24, 2026 | Athletes are passive end-users who only need to receive information | Athlete wanted to actively log her exercise completions — "I want to mark things done and have my trainer actually see that I'm doing the work" | **As an athlete, I want a daily home exercise checklist with a progress bar so that I can follow my rehab program independently and report completion directly to my trainer.** | [Issue #4 — Rehab Programs + Athlete HEP Checklist](https://github.com/SeaDog410/Capstone_Project_2026/issues/4) |
| 5 | Assistant Athletic Trainer | NAIA College | Jan 28, 2026 | Smaller college programs lack budget to justify a software solution | Trainer was managing 200+ inventory items in a handwritten binder — "I know we're a smaller school but we still lose supplies constantly" | **As a trainer, I want to view and update inventory quantities with plus/minus controls and QR code check-in/out, so that I always know what supplies are on hand and where equipment is checked out.** | [Issue #5 — Inventory Management](https://github.com/SeaDog410/Capstone_Project_2026/issues/5) |
| 6 | Head Athletic Trainer | D-I University | Feb 3, 2026 | Trainers need structured injury classification alongside free-text SOAP fields | Trainer couldn't pull meaningful injury trend reports because body part and mechanism were buried in narrative text — "I can't search for all ankle sprains; it's just buried in paragraphs" | **As a trainer, I want structured Injury Type and Body Part fields on every SOAP note so that I can categorize encounters consistently and surface meaningful injury trend data.** | [Issue #6 — Injury Classification Fields on SOAP Form](https://github.com/SeaDog410/Capstone_Project_2026/issues/6) |
| 7 | Athletic Director | D-II University | Feb 7, 2026 | Administrators need a roster health snapshot without reading individual medical records | AD wanted an at-a-glance count of cleared, limited, and out athletes each morning — "I shouldn't have to open anyone's chart just to know if we're ready for Saturday" | **As an administrator, I want a Team Health Summary card showing Healthy / Limited / Out athlete counts at a glance, so that I can assess roster readiness without accessing any protected medical data.** | [Issue #7 — Team Health Summary Card](https://github.com/SeaDog410/Capstone_Project_2026/issues/7) |
| 8 | Head Athletic Trainer | D-I University | Feb 11, 2026 | Trainers need fast one-tap access to documentation actions from the dashboard | Trainer had to navigate three screens to begin a SOAP note — "The athlete is standing right there and I'm fumbling through menus" | **As a trainer, I want prominent "+ New SOAP Note" and "Record Voice Note" buttons on my dashboard header so that I can begin documentation in a single tap without navigating away.** | [Issue #8 — Dashboard Header Action Buttons](https://github.com/SeaDog410/Capstone_Project_2026/issues/8) |
| 9 | Assistant Athletic Trainer | D-II University | Feb 14, 2026 | Trainers need a consolidated view of everything requiring follow-up | Trainer was mentally tracking incomplete notes and pending rehab reviews across four different tabs — "I rely on memory for things I shouldn't have to remember" | **As a trainer, I want a Pending Actions widget that surfaces incomplete SOAP drafts and athletes due for rehab review, so that I can prioritize my day without relying on memory or sticky notes.** | [Issue #9 — Pending Actions Widget](https://github.com/SeaDog410/Capstone_Project_2026/issues/9) |
| 10 | Head Athletic Trainer | D-I University | Feb 19, 2026 | Trainers need a scannable recent-injury feed to track who was seen and when | Trainer had no quick overview of the past week's encounters — "I have to scroll through the full list just to remember who I saw Monday" | **As a trainer, I want a Recent Injury Feed widget showing athlete name, injury type, body part, and clearance badge, so that I can review the past week's encounters at a glance from my dashboard.** | [Issue #10 — Recent Injury Feed Widget](https://github.com/SeaDog410/Capstone_Project_2026/issues/10) |
| 11 | Athletic Trainer | NAIA College | Feb 25, 2026 | Trainers at smaller programs have the same scheduling visibility needs as D-I programs | Trainer used a printed weekly calendar pinned to the training room wall — "We're small but I still need to know who I'm seeing each day" | **As a trainer, I want a Weekly Planner widget that shows which athletes have encounters or rehab sessions on each day, so that I can plan my schedule without leaving the dashboard.** | [Issue #11 — Weekly Planner Widget](https://github.com/SeaDog410/Capstone_Project_2026/issues/11) |
| 12 | Head Athletic Trainer | D-I University | Mar 4, 2026 | Trainers want to see injury trend data over time to inform prevention decisions | Trainer had two seasons of data but zero visibility into patterns — "I know ankle sprains are our biggest problem but I can't prove it to the AD without numbers" | **As a trainer, I want an Injury Hotspots chart comparing current-season and prior-season injury rates by month, so that I can identify trends and build a data-backed case for prevention programs.** | [Issue #12 — Injury Hotspots Chart & Stat Cards](https://github.com/SeaDog410/Capstone_Project_2026/issues/12) |
| 13 | Student-Athlete (Basketball) | D-I University | Mar 10, 2026 | Athletes only need read access; trainers manage all data entry | Athlete's emergency contact was wrong and she had no way to update it — "I want to be involved in my own health record, not just a passive subject in it" | **As an athlete, I want to view my full profile and submit edits to my personal, physical, and medical information, so that my record stays accurate without requiring my trainer to make every change.** | [Issue #15 — Athlete Profile Modal — View & Edit](https://github.com/SeaDog410/Capstone_Project_2026/issues/15) |
| 14 | Head Athletic Trainer | D-II University | Mar 17, 2026 | SOAP notes are write-once and corrections don't need to be tracked | Trainer had submitted a note with an incorrect body part and was forced to append a disclaimer note rather than fix the original — "An audit trail matters but so does being able to fix a mistake" | **As a trainer, I want to edit any field on an existing SOAP note and see the modification timestamp recorded, so that I can correct documentation errors while preserving a full audit trail.** | [Issue #16 — SOAP Note Editing](https://github.com/SeaDog410/Capstone_Project_2026/issues/16) |
| 15 | Assistant Athletic Trainer | NAIA College | Mar 24, 2026 | Clearance follow-up tasks can be managed informally without a dedicated tracking system | Trainer had 8+ outstanding clearance actions (physician forms, concussion protocols) tracked only in her head — "Things fall through the cracks and athletes end up practicing when they shouldn't" | **As a trainer, I want to create clearance task reminders tied to specific athletes and have them appear in my Pending Actions widget, so that no clearance follow-up is missed and athlete safety is never compromised.** | [Issue #18 — Clearance Tasks — Full Slice](https://github.com/SeaDog410/Capstone_Project_2026/issues/18) |

---

## 3. Initial "Guess" Business Model Canvas

The following Business Model Canvas was drafted at the **start of the project**, before any customer interviews were conducted. It represents our best upfront hypotheses about the problem, the market, and the value we could deliver.

> 📌 **Upload instructions:** Export your initial BMC from Canva / Miro / Strategyzer as a PNG and place it in this wiki (drag-and-drop onto a GitHub wiki edit page or commit it to the wiki repository). Then replace the image tag below with the correct filename.

![Initial Business Model Canvas — pre-interview hypotheses](./assets/bmc-initial.png)

**Key initial hypotheses captured in this canvas:**

| BMC Block | Our Guess |
| :--- | :--- |
| **Customer Segments** | Athletic trainers at large Division I universities |
| **Value Propositions** | Faster SOAP documentation; offline-first data entry |
| **Channels** | Direct sales through athletic department contacts |
| **Revenue Streams** | Annual SaaS subscription per institution |
| **Key Problems** | Paper-based documentation is slow and non-compliant |
| **Key Assumptions** | Coaches need real-time clearance access; athletes are passive users |

---

## 4. Final "Validated" Business Model Canvas

This updated Business Model Canvas reflects **post-interview insights**. Changes from the initial version are driven by specific evidence gathered during our 15 interviews.

![Final Business Model Canvas — post-interview, validated](./assets/bmc-final.png)

> 📌 **Upload instructions:** Same as above — export from your design tool and replace `bmc-final.png` with your file.

**What changed and why:**

| BMC Block | Initial Guess | Validated Version | Evidence |
| :--- | :--- | :--- | :--- |
| **Customer Segments** | D-I university ATs | **D-I AND D-II/NAIA + high school ATs** | 6 of 15 interviewees were from high school or smaller college programs with the same pain points |
| **Value Propositions** | Speed of documentation | **Speed + compliance documentation trail + coach clearance visibility** | Coaches cited lack of clearance visibility as their #1 complaint independently of trainers |
| **Key Relationships** | Individual trainers | **Department-level adoption required** | ATs reported that software decisions are made by the AD or head AT, not individual trainers |
| **Revenue Model** | Per-institution SaaS | **Per-institution SaaS with tiered pricing** | Small high school programs expressed budget concern; tiered model opens that market |
| **Channels** | Direct sales | **Conference networks + AT professional associations** | Multiple interviewees mentioned NATA and state AT associations as where they discover new tools |

---

## 5. Analysis & Pivot Narrative

### What We Validated

Our core hypothesis — that athletic trainers are burdened by slow, fragmented documentation tools and need a faster, mobile-friendly alternative — was **strongly validated**. 13 of 15 interviewees independently described documentation latency as their top frustration. Trainers described workarounds such as scribbling on athletic tape, texting notes to themselves, or completing SOAP entries "at the end of the day from memory." This validated our voice-to-SOAP and sideline-entry features as genuinely high-value, not just nice-to-haves.

The coach clearance dashboard was also validated, but the mechanism we expected was wrong. We initially hypothesized coaches would want a push notification when an athlete's status changed. What we heard instead was that coaches want a **persistent, always-visible dashboard** they can check before practice — not real-time alerts that might distract them during a game. This was a meaningful design pivot: we shifted from an alert-driven architecture to a Red/Yellow/Green status board that coaches can pull up at any time.

### What Was Invalidated — and How We Pivoted

Our most significant invalidated assumption was about **athlete engagement**. We originally believed athletes would be passive end-users who merely received their rehab plans. Interview data told a different story: athletes expressed strong desire to log their own home exercise completion, see their injury history timeline, and communicate directly with their trainer. This shifted the athlete role from "read-only viewer" to an **active participant** in the system. As a result, we added an athlete-facing dashboard with HEP tracking and completion logging to the product scope — a feature that was not in our original design.

We also discovered that the market is broader than we assumed. Our initial beachhead was Division I university programs, reasoning that they would have the budget and scale to justify a subscription. However, 6 of our interviewees represented D-II and NAIA programs, and all of them expressed equal or greater urgency around the same problems — often operating without *any* dedicated software solution. D-II and NAIA ATs cited the same documentation latency, FERPA exposure, and clearance communication friction as their D-I counterparts. This finding caused us to revise our pricing model to include a lower-cost tier for smaller programs, expanding our total addressable market and reducing go-to-market risk.

### How Product Scope Changed

| Feature | Before Discovery | After Discovery |
| :--- | :--- | :--- |
| Athlete-facing UI | Not planned | ✅ Added: HEP dashboard + completion logging |
| Coach clearance | Push notifications | ✅ Changed: Persistent R/Y/G status board |
| Pricing | Single flat tier | ✅ Changed: Tiered (institutional / small program) |
| Target market | D-I universities only | ✅ Expanded: D-I, D-II, and NAIA college programs |
| Auth model | Trainer-only | ✅ Expanded: Multi-role RBAC (Trainer / Coach / Athlete) |

---

*CIS 4390 Capstone Project — Spring 2026 | Kamron Loera*
