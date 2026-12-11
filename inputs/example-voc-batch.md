# VoC Batch: Security Questionnaire Workflow (4 Sources)

**Research focus:** [From `context/research-goals.md` — e.g., messaging refresh for security-questionnaire buyers]
**Batch date:** [YYYY-MM-DD]
**Sources:** 4 (2 discovery calls, 1 win/loss call, 1 support ticket + CS check-in)
**Distinct accounts:** 4 (one source per account — no account appears twice)
**Sample composition:** Prospects: 2 (S1, S2) · Active customers: 2 (S3 won, S4 active/at-risk) · Churned: 0
**Known sampling bias:** [Restate from research-goals.md — e.g., "no churned accounts; S3 is a won deal, so this batch over-represents success"]

> **Small-sample caveat:** 4 sources / 4 accounts is a thin batch. The skill should state this at the top of the output and avoid presenting any theme as a general pattern. Rank by breadth within this batch only.

---

## Source 1 (S1) — Discovery call
- **Role:** Security Lead — *stated*
- **Company:** B2B SaaS, 160 employees — *stated*
- **Stage:** Prospect
- **Trigger stated:** "VP of Sales said two Q4 deals are stalled in InfoSec review"

> "Right now I'm basically babysitting a master Excel sheet. Every time an enterprise prospect sends a 200-row questionnaire, I spend half my Tuesday hunting down answers from old tabs and pinging engineers who ignore me until Friday. We only started looking for a tool because our VP of Sales said two Q4 deals are stalled in InfoSec review."

**Extraction:**
- **Pain:** Manual answer-hunting across old tabs; Slack pings to engineers who don't respond until Friday.
- **Cost stated:** "Half my Tuesday" per questionnaire; 200-row questionnaires.
- **Workaround:** Master Excel sheet `[WORKAROUND]`
- **Trigger:** Two Q4 deals stalled in InfoSec review — *Observation, buyer-stated.*
- **Persona:** Security Lead (operator).
- **Desired outcome:** Not stated explicitly — implies faster answer retrieval, but don't infer beyond that.

---

## Source 2 (S2) — Discovery call
- **Role:** VP of Engineering — *stated*
- **Company:** FinTech, 95 employees — *stated*
- **Stage:** Prospect
- **Trigger stated:** None explicit — the recurring cost is stated, but no event or deadline.

> "My senior devs are getting pulled out of sprint planning to answer the exact same SOC 2 and encryption questions every single week. I don't care about fancy AI dashboards—I just want to stop paying $180/hour engineering talent to copy-paste compliance answers."

**Extraction:**
- **Pain:** Senior engineers pulled out of sprint planning weekly to answer repeated SOC 2 / encryption questions.
- **Cost stated:** $180/hour engineering time, weekly.
- **Workaround:** Engineers themselves copy-paste compliance answers `[WORKAROUND]`
- **Trigger:** None stated — *do not infer one.* The pain is chronic, not event-driven.
- **Persona:** VP of Engineering (economic buyer).
- **Objection to note:** "I don't care about fancy AI dashboards" — a buyer-side rejection of feature-led messaging. Useful for the hook bank.

---

## Source 3 (S3) — Win/Loss call (Won)
- **Role:** Head of RevOps — *stated*
- **Company:** HR Tech, 210 employees — *stated*
- **Stage:** Active customer (won)
- **Trigger stated:** Implicit — CFO demo created a deadline ("finished a buyer questionnaire the same afternoon before our CFO demo").

> "We tried another compliance platform last year and canceled because setting up their content library took two months. With your tool, we uploaded three past spreadsheets and finished a buyer questionnaire the same afternoon before our CFO demo."

**Extraction:**
- **Pain (prior):** Previous vendor's content library setup took two months → cancellation.
- **Winning factor:** Uploaded three spreadsheets and completed a questionnaire same afternoon.
- **Cost/time stated:** "Two months" (prior vendor) vs. "same afternoon" (us).
- **Workaround:** None stated.
- **Trigger:** CFO demo created urgency — *Observation, buyer-stated.*
- **Persona:** Head of RevOps (champion / economic buyer).
- **Competitive alternative named:** "Another compliance platform" — unnamed, but a real switching story.

---

## Source 4 (S4) — Support ticket + CS check-in
- **Role:** Compliance Manager — *stated*
- **Company:** HealthTech, 130 employees — *stated*
- **Stage:** Active customer — at churn risk (explicitly says renewal is in question)
- **Trigger stated:** Renewal decision + legal counsel refusing to create a login

> "The auto-fill saves me hours, but right now I still have to export the whole draft to Excel and email it to our legal counsel for sign-off because she refuses to create another login just to review 12 answers. If we can't fix that handoff before renewal, I'm not sure I can justify the seat cost."

**Extraction:**
- **Pain:** Export-to-Excel handoff for legal sign-off; legal counsel won't create a login.
- **Cost stated:** "Saves me hours" on auto-fill (positive), but the handoff remains.
- **Workaround:** Export to Excel + email to legal `[WORKAROUND]`
- **Churn signal:** Explicit — "If we can't fix that handoff before renewal, I'm not sure I can justify the seat cost." **This is a named churn risk, not a silent one.**
- **Trigger:** Renewal date + legal workaround persisting. *Observation, buyer-stated.*
- **Persona:** Compliance Manager (end user / champion).

---

## Account map
| Account | Source | Stage | Persona | Appears once? |
|---|---|---|---|---|
| A1 (B2B SaaS, 160) | S1 | Prospect | Security Lead | Yes |
| A2 (FinTech, 95) | S2 | Prospect | VP Engineering | Yes |
| A3 (HR Tech, 210) | S3 | Active (won) | Head of RevOps | Yes |
| A4 (HealthTech, 130) | S4 | Active (at risk) | Compliance Manager | Yes |

**No account appears in more than one source.** Every count in the analysis is therefore also an account count — but only because this batch is unusually clean. Don't assume that holds for larger batches.

## Extraction notes for the skill
- **Two triggers are event-based** (S1: stalled Q4 deals; S3: CFO demo). **One trigger is a deadline with a named consequence** (S4: renewal). **One source has no trigger** (S2) — do not manufacture one from the chronic pain.
- **One workaround in three of four sources** (Excel master sheet, copy-paste, export-to-legal). That's the strongest cross-account signal in the batch: **3 of 4 accounts** name a spreadsheet-based workaround. This should anchor the pain clusters.
- **S4 is a named churn risk, not a silent one.** She says renewal is at stake. Treat as high-confidence churn signal, not an inference.
- **S3 is a won deal** — its quote is about switching *from* a competitor, which is buying-trigger material, not churn material. Don't file it under churn.
- **S2's "I don't care about fancy AI dashboards"** is an objection to feature-led messaging. Goes in the hook bank under objection hooks, not in pain clusters.
- **No metric on time saved is stated** beyond "half my Tuesday" and "hours." Don't compute a percentage.

## Sample limitations
- **N=4.** Any theme is at most 3 of 4 accounts. State denominators; do not say "customers consistently…"
- **No churned accounts.** The batch can show named churn *risk* (S4) but cannot show why customers actually left.
- **No economic-buyer language from active customers** — S2 is a prospect. Expansion messaging isn't supported by this batch.
- **One won deal only.** Switching triggers are 1 account deep (S3).
