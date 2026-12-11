# VoC Synthesis Guardrails

Read on every run by the voc-insights skill. This file holds **process rules** — how to synthesize customer research honestly. Research scope and hypotheses live in `context/research-goals.md`.

## Rules for trustworthy customer research
- **Resist recency and loudness bias.** Rank themes by breadth across distinct **accounts**, not emotional intensity from a single transcript.
  - *Test:* if a theme ranks high because one account was emotional about it, it's mis-ranked. Check the account count.
  - *Rule:* the loudest account gets one vote, same as everyone else.
- **Keep messy buyer words.** Phrases like "babysitting spreadsheets" or "chasing people on Slack" convert far better than polished corporate summaries.
  - *Test:* if a quote sounds like it could appear in a press release, it probably isn't verbatim.
  - *Rule:* do not sanitize buyer slang, grammar, or profanity. Quote it as said, or don't quote it.
- **Flag silent churn early.** Workarounds are churn signals even when customers sound polite.
  - *Watch for:* exporting to CSV, building side-spreadsheets, delaying onboarding, hiring around the tool, using "for now" or "we've been making it work."
  - *Rule:* every workaround named in a source is a potential churn trigger — file it in the triggers deliverable, not just the pain clusters.
- **Count accounts, not mentions.** One customer repeating a complaint four times is **1 account**, not 4 signals.
  - *Test:* does every cluster state "N of M accounts"? If it says "5 mentions," it's not a finding yet.
- **Name the denominator.** "5 of 12 accounts" is a finding; "5 mentions" is not.
- **Distinguish frequency from breadth.** "Mentioned in 80% of calls" and "mentioned by 80% of accounts" are different claims. Say which one you mean.
- **Flag single-account themes.** A theme from one account is a hypothesis, not a pattern. Mark it `[SINGLE ACCOUNT]`.
  - *Exception:* if the single account is large or strategic, say so — a whale's complaint may matter even at N=1. Label it `[SINGLE ACCOUNT — STRATEGIC]` and explain why.

## Rules for quotes
- **Strict verbatim.** Every phrase inside quotation marks appears word-for-word in the input.
  - No grammar fixes. No merging two quotes. No trimming to the "good part."
- **Attribute every quote.** Speaker role + source (call date, ticket ID, survey). No attribution → `[ATTRIBUTION NEEDED]`.
- **Never invent speaker roles.** If the input doesn't say "VP of Ops," don't assign one. Use `[ROLE UNKNOWN]`.
- **Separate quote from interpretation.** A summary of what a buyer *meant* is not a quote. Label it `[PMM SUMMARY]` and keep it out of the verbatim bank.

## Rules for observation vs. interpretation
- **Label every finding** as **Observation** (directly stated by buyers) or **Interpretation** (inferred by us).
- **No interpretation disguised as observation.** "Buyers want X" is an observation only if a buyer said it.
- **Recommendations are ours.** Label them `[PMM RECOMMENDATION]` — never attribute them to buyers.
- **Pair evidence with reading.** An interpretation with no observation next to it is unsupported; an observation with no interpretation is inert. Put them side by side.

## Banned synthesis filler
| Avoid | Why | Instead |
|---|---|---|
| "Users want a seamless experience" | Names no task, no friction | Name the specific task that's breaking |
| "Customers desire better efficiency" | Empty abstraction | Name the time cost — hours, steps, handoffs |
| "Streamline their workflow" | Says nothing about *what* | Name which step in the workflow stalls |
| "Improve collaboration" | Generic | Name who's waiting on whom |
| "Better visibility" | Vague | Name what can't be seen and what it costs |
| "More control" | Unmeasurable | Name the decision they can't make today |

**Rule:** always state *what* specific task is breaking and *why*. A theme that can't name both isn't ready to be a cluster.

## Rules for the samples behind the analysis
- **Name the sample size and composition** at the top of any output: N sources, M accounts, and the mix (interviews / tickets / churn calls).
- **Restate the sampling bias** from `context/research-goals.md` in the rigor check — don't bury it.
- **Caveat small samples explicitly** if fewer than 3 sources or fewer than 3 accounts. Don't generalize silently.
- **Flag stale sources.** Anything outside the recency window gets a note; a 2022 quote shouldn't rank alongside a 2025 one without a flag.

## When rules conflict
- **Verbatim beats tidy.** The buyer's exact words win over grammar, length, or house style.
- **Accuracy beats volume.** A smaller, verified theme set beats a larger set with inflated counts.
- **Breadth beats frequency.** If a theme is mentioned often by one account and rarely by many, report breadth first.
- **Observation beats narrative.** If the data doesn't support the story the team wants, say what the data says.
- **Clarity beats diplomacy.** If a customer's complaint is uncomfortable, quote it anyway — sanitizing it is how research becomes useless.
