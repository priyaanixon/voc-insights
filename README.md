# voc-insights
Claude skill that analyzes customer interviews and support tickets to cluster pain points, extract verbatim buyer hooks, and surface buying or churn triggers.
# VoC Insights (Claude)

Turn raw discovery call transcripts, win/loss notes, and support ticket exports into clustered pain themes, copy-ready verbatim buyer hooks, and prioritized buying or churn triggers.

## What you get
- **Pain & friction clusters** — ranked by distinct accounts (not mention count), with root bottlenecks separated from symptoms, and every theme stating "N of M accounts."
- **Verbatim hook bank** — word-for-word buyer quotes mapped to copy use cases (hero, pain, objection, urgency), with attribution required and paraphrase quarantined in its own section.
- **Buying & churn trigger map** — event-based "why now?" catalysts and early churn signals, each labeled Observation or Interpretation, each with a denominator and an owner.
- **A rigor check** — source inventory, cluster denominators, quote-integrity count, single-account flags, and three next steps, saved as `00-rigor-check.md`.
- **Account counting** — one customer repeating a complaint four times is 1 account, not 4 signals. The sample math is stated in every deliverable.

## What this showcases (Product Marketing)
- **Research rigor over anecdotes:** Weights pain themes by breadth across accounts instead of letting one loud customer skew strategy — and flags single-account themes as hypotheses, not patterns.
- **Buyer-language grounding:** Extracts exact customer phrasing for landing pages, ads, and sales decks instead of internal product jargon — including slang, profanity, and messy grammar, because that's what converts.
- **Lifecycle signal detection:** Separates urgent buying triggers ("why now?") from silent churn risks — and treats a customer who never complains as a question, not a success.
- **Observation vs. interpretation:** Every finding is labeled. Our recommendations are tagged `[PMM RECOMMENDATION]` and never attributed to buyers.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/research-goals.md` and `context/voc-guardrails.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `VoC Insights`.
2. Open `.claude/skills/voc-insights/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/research-goals.md`
   - `context/voc-guardrails.md`
   - All 3 files inside `.claude/skills/voc-insights/templates/`
4. Start a chat in that project and paste 2–10 transcripts, survey responses, or support tickets (or test with `inputs/example-voc-batch.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the three templates into a normal chat along with your transcripts — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/voc-insights.git
   cd voc-insights
