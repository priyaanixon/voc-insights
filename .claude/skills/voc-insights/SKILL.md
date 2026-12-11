---
name: voc-insights
description: Analyze multiple customer interview transcripts, call notes, or support tickets to cluster recurring pain points, extract verbatim buyer hooks, and flag buying or churn triggers.
---

# VoC Insights

## Step 1: Load research context and audit sources
1. Read `context/research-goals.md` and `context/voc-guardrails.md` if available. If either is missing, proceed but flag it in the rigor check.
2. Read all transcripts, tickets, or survey notes in the user's input.
   - **Small-sample caveat:** if fewer than 3 sources are provided, or speaker roles/segments are unclear, state the caveat explicitly at the top of the output before proceeding. Do not silently generalize.
   - **Do not ask** clarifying questions unless the input is unreadable — VoC work tolerates messy sources better than it tolerates a stalled analysis.
3. Tag each distinct source (`Source 1`, `Source 2`, etc.) with:
   - **Role / persona** — as stated. If not stated, `[ROLE UNKNOWN]`.
   - **Company profile** — size, industry, plan tier, if stated.
   - **Stage** — prospect, active customer, expansion, or churn risk.
   - **Core friction, desired outcome, and trigger events** — one line each, in the buyer's words where possible.
   - **Attribution** — call date, ticket ID, or survey name. Missing → `[ATTRIBUTION NEEDED]`.

4. **Build an account map before clustering.** List every distinct account and which sources belong to it. One account may appear in multiple sources; count it once per theme.

## Step 2: Build the 3 core deliverables
Follow the matching template for each section. Apply `context/voc-guardrails.md` and the repo's global rules — especially *count accounts, not mentions*, *strict verbatim accuracy*, and *separate observation from interpretation*.

1. **Pain & friction clusters** (`templates/pain-clusters.md`):
   - Rank themes by **how many distinct accounts** raised them — not by mention count.
   - **Name the denominator.** "5 of 9 accounts" — not "5 mentions."
   - **Separate symptoms from root bottlenecks.** "Too many spreadsheets" is a symptom; "no single source of truth" is the root.
   - **Flag single-account themes** as `[SINGLE ACCOUNT]` — a hypothesis, not a pattern.
   - Every cluster cites source IDs (`Sources 1, 3, 4`) **and** account IDs.

2. **Verbatim hook bank** (`templates/verbatim-hooks.md`):
   - **Exact, unedited buyer phrases only.** No grammar fixes, no merged quotes, no paraphrase inside quotation marks.
   - Map each hook to a copy use case (hero headline, pain agitation, objection handling).
   - **Attribute every quote** — speaker role + source. No attribution → `[ATTRIBUTION NEEDED]`.
   - **Quotes without quotation marks are interpretations, not quotes.** If a phrase is our summary, label it `[PMM SUMMARY]` and keep it out of the bank.

3. **Buying & churn triggers** (`templates/triggers-signals.md`):
   - **"Why now?" catalysts** that accelerate deals — from prospect and expansion sources.
   - **Early warning signs** of churn — from churn-risk and at-risk active customer sources.
   - **Label each trigger as Observation or Interpretation.** A buyer who says "we need this before our audit" is an observation. "Audit season drives urgency" is an interpretation unless a buyer said it.
   - **Name the denominator** for each trigger: how many accounts showed it.

## Step 3: Output
- **In Claude web / Projects:** Return all 3 deliverables plus the rigor check in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[batch-slug]/`:
  - `01-pain-clusters.md`
  - `02-verbatim-hooks.md`
  - `03-triggers-signals.md`
  - `00-rigor-check.md` (the Step 4 check, written to file)

## Step 4: Research rigor check
Before finishing, verify and record:
- **Source inventory:** total sources, distinct accounts, and the account-to-source map. State the ratio.
- **Cluster denominators:** every cluster states "N of M accounts." Quote any cluster that uses a vague quantifier ("many," "several," "most").
- **Quote integrity:** every quotation mark contains a phrase that appears word-for-word in the input. Count quotes and flag any that were edited, merged, or paraphrased.
- **Attribution status:** count `[ATTRIBUTION NEEDED]` and `[ROLE UNKNOWN]` tags.
- **Single-account themes:** list every `[SINGLE ACCOUNT]` finding and confirm it's not presented as a pattern.
- **Observation vs. interpretation:** count `[PMM RECOMMENDATION]` and `[PMM SUMMARY]` items; confirm none are attributed to buyers.
- **Small-sample caveat:** if fewer than 3 sources or fewer than 3 accounts, confirm the caveat appears at the top of the output.
- **The 3 next steps:**
  1. **#1 messaging shift** backed by this batch — and which cluster supports it.
  2. **1 blind spot** missing from the interviews — what question wasn't asked, or which segment/role is absent.
  3. **1 follow-up question** to add to future discovery calls — tied to the weakest cluster or the blind spot.

## Rules
- **Strict verbatim accuracy.** Every quote inside quotation marks appears word-for-word in the inputs. No paraphrase inside quotes, no invented roles.
- **Count accounts, not mentions.** One customer repeating a complaint four times is 1 account, not 4 signals.
- **Separate observation from interpretation.** Label every finding.
- **Flag, don't fill.** When a detail is unknown, tag it — don't write something plausible.
