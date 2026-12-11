# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Verbatim accuracy
- **Strict verbatim accuracy.** Every quote inside quotation marks must appear word-for-word in the provided inputs. Never paraphrase inside quotes, never merge two quotes into one, never clean up grammar.
- **Quote the exact fragment.** A quote must be the buyer's actual words — not a summary wrapped in quotation marks. If you can't find the exact line, don't quote it.
- **Never invent speaker roles.** If the input doesn't say "VP of Ops," don't assign one. Use `[ROLE UNKNOWN]` or the role as stated.
- **Attribute every quote.** Speaker + source (call date, ticket ID, survey). No attribution → `[ATTRIBUTION NEEDED]`.
- **Separate quote from interpretation.** If you're summarizing what a buyer *meant* rather than quoting what they *said*, drop the quotation marks and label it as interpretation.

## Counting discipline
- **Count accounts, not mentions.** If one customer repeats the same complaint four times in one call, count it as **1 account/source**, not 4 signals.
- **One account = one data point per theme.** A customer who mentions a theme in three separate calls is still one account on that theme.
- **Name the denominator.** "5 of 12 accounts" is a finding; "5 mentions" is not. Always state the base.
- **Distinguish frequency from breadth.** "Mentioned in 80% of calls" and "mentioned by 80% of accounts" are different claims. Say which one you mean.
- **Flag single-account themes.** A theme from one account is a hypothesis, not a pattern. Mark it `[SINGLE ACCOUNT]`.

## Observation vs. interpretation
- **Label every finding.** State whether it's directly stated by buyers (**Observation**) or inferred as a PMM recommendation (**Interpretation**).
- **No interpretation disguised as observation.** "Buyers want X" is an observation only if a buyer said it. Otherwise it's "we recommend X because…"
- **Recommendations are ours, not theirs.** A recommended action is labeled `[PMM RECOMMENDATION]` — never attributed to buyers.
- **Keep the evidence and the reading adjacent.** An interpretation with no observation next to it is unsupported; an observation with no interpretation is inert. Pair them.

## Format
- **Match templates.** Keep the exact headings and tables from `.claude/skills/voc-insights/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.
- **Preserve structure unless asked.** Don't merge sections or "improve" the template's shape mid-task.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save files under `outputs/YYYY-MM-DD-[batch-slug]/`.
- **Always include the QA check** when the skill defines one — saved as a numbered file in Code/Cowork, or a final section in chat.

## When rules conflict
- **Verbatim beats tidy.** In any quote, the buyer's exact words win over grammar, length, or house style.
- **Accuracy beats volume.** A smaller, verified theme set beats a larger set with inflated counts.
- **Breadth beats frequency.** If a theme is mentioned often by one account and rarely by many, report breadth first.
- **Observation beats narrative.** If the data doesn't support the story the team wants, say what the data says.
