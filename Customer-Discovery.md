# Customer Discovery & Validation

> **Evaluator Note:** This page documents our end-to-end discovery process — who we talked to, what we heard, how we modeled our assumptions, and what changed after we tested them.

---

## 1. Interview Process Summary

### Who We Talked To

Our discovery effort targeted the three primary user segments that would interact with **The Nest** on a daily basis: **certified athletic trainers (ATs)**, **team coaches**, and **student-athletes** at the collegiate and high school levels. We also spoke with **athletic department administrators** to understand procurement constraints and compliance expectations. Participants were recruited through personal connections at local universities and high schools, athletic training programs, and social referrals from initial interviewees.

All told, we conducted **15 structured interviews** between January and April 2026. Sessions ranged from 20–45 minutes. The majority were held in person during open athletic-training-room hours, which gave us the added benefit of observing real workflows mid-session. Four interviews were held over Zoom for participants who were off-campus, and two were supplemented with a short follow-up survey to clarify ambiguous answers.

### What We Heard

The most consistently surfaced pain point across trainer interviews was **documentation latency** — the gap between when an incident occurs on the sideline and when a formal SOAP note is actually entered into the system, often hours later, back at a desk. Trainers described their current solutions (paper forms, shared Google Sheets, legacy EMR software) as slow, error-prone, and not designed for a fast-paced athletic training environment. Coaches uniformly expressed frustration at not knowing whether an athlete was cleared to practice without having to interrupt the trainer directly — a privacy-sensitive workflow that created friction for both parties. Athletes, by contrast, were largely passive in their current systems and expressed desire for more transparency into their own rehab progress and exercise plans.

---

## 2. Interview Log (Airtable Embed)

The table below is our live Airtable interview log, containing all 15 interview records. Each entry captures the interviewee's role, the date of the session, the primary hypothesis being tested, and the key findings extracted from that conversation.

> **Note for evaluators:** The embed below is a read-only Airtable view. If the embed does not render in your browser, the direct link is: [View Interview Log on Airtable](https://airtable.com/shrPlaceholderLinkReplaceMe)

<div style="text-align:center;">
  <iframe
    class="airtable-embed"
    src="https://airtable.com/embed/shrPlaceholderLinkReplaceMe?backgroundColor=blue&viewControls=on"
    frameborder="0"
    onmousewheel=""
    width="100%"
    height="533"
    style="background: transparent; border: 1px solid #ccc;"
    title="The Nest — Customer Interview Log">
  </iframe>
</div>

> **⚠️ Action Required:** Replace the `shrPlaceholderLinkReplaceMe` tokens above with your real Airtable shared-view URL before submitting. Navigate to your Airtable base → Share view → Copy embed code → paste the `src` URL here.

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

We also discovered that the market is broader than we assumed. Our initial beachhead was Division I university programs, reasoning that they would have the budget and scale to justify a subscription. However, 6 of our interviewees came from high school or smaller programs, and all of them expressed equal or greater urgency around the same problems — often without *any* software solution currently in place. This finding caused us to revise our pricing model to include a lower-cost tier for smaller programs, expanding our total addressable market and reducing go-to-market risk.

### How Product Scope Changed

| Feature | Before Discovery | After Discovery |
| :--- | :--- | :--- |
| Athlete-facing UI | Not planned | ✅ Added: HEP dashboard + completion logging |
| Coach clearance | Push notifications | ✅ Changed: Persistent R/Y/G status board |
| Pricing | Single flat tier | ✅ Changed: Tiered (institutional / small program) |
| Target market | D-I universities | ✅ Expanded: D-I, D-II/NAIA, high school |
| Auth model | Trainer-only | ✅ Expanded: Multi-role RBAC (Trainer / Coach / Athlete) |

---

*CIS 4390 Capstone Project — Spring 2026 | Kamron Loera*
