# Buying & Churn Trigger Map

**Sources analyzed:** [N] · **Distinct accounts:** [M] · **Buying triggers:** [N themes] · **Churn signals:** [N themes]
**Sample coverage:** Prospects: [N] · Active customers: [N] · Churn-risk: [N] · Churned: [N]
**Sample bias:** [Restated from `context/research-goals.md` — required]

> **Rules before you fill this in:**
> - **Name the denominator.** Every trigger states "N of M accounts" — not "several."
> - **Label every row.** Observation (a buyer said it) vs. Interpretation (we inferred it). No unlabeled rows.
> - **Triggers are events, not feelings.** "Their audit is in March" is a trigger. "They're stressed" is not.
> - **Churn signals include silence.** Workarounds, stalled setup, and polite non-adoption are signals — a customer who never complains is not evidence of success.

---

## Buying triggers ("why now?" catalysts)

Ranked by distinct accounts. A trigger without a denominator is an anecdote.

| # | Trigger event | What happens internally | Urgency | Accounts (N of M) | Evidence type | Sources | Accounts |
|---|---|---|---|---|---|---|---|
| 1 | [e.g., First enterprise deal stuck in security review] | [Manual process breaks under deadline] | High | [N of M] | Observation | S1, S3 | A1, A3 |
| 2 | [e.g., Audit deadline or leadership change] | [Need verifiable paper trail] | High | [N of M] | Observation | S2 | A2 |
| 3 | [e.g., Headcount crossed a reporting threshold] | [Spreadsheet process stops scaling] | Medium | [N of M] | Interpretation — `[PMM RECOMMENDATION]` | S4, S6 | A4, A6 |

**Column notes:**
- **Urgency** is not the same as breadth. A high-urgency trigger from one account is still one account — say so in the notes.
- **Evidence type** required per row. An inferred trigger must be labeled.
- **Trigger event** must be an event or deadline, not a state of mind.

### Trigger detail
Expand the top triggers below the table.

#### Trigger 1: [Event]
- **What buyers said (verbatim):** "[Exact quote]" — *[Role]*, [Source ID]
- **The deadline or event:** [e.g., "audit in March," "board meeting," "renewal date"]
- **What breaks internally:** [The manual process or workaround that stops working]
- **Accounts affected:** [N of M], which personas
- **Messaging implication:** [e.g., "Lead with time-to-first-export, not feature depth"]

---

## Churn & drop-off warning signals

| # | Early warning signal | Underlying risk | Accounts (N of M) | Evidence type | Sources | Accounts | Recommended action | Owner |
|---|---|---|---|---|---|---|---|---|
| 1 | [e.g., Exporting back to Excel to get sign-off] | [Low team adoption outside single user] | [N of M] | Observation | S4 | A4 | [e.g., Slack approval onboarding guide] | CS |
| 2 | [e.g., Stalled setup after week 1] | [Perceived setup complexity] | [N of M] | Observation | S2 | A2 | [e.g., Pre-built template import] | CS / PMM |
| 3 | [e.g., Customer went quiet after onboarding] | [Silent churn — no complaints, no usage] | [N of M] | Interpretation — `[PMM RECOMMENDATION]` | S5 | A5 | [e.g., 14-day check-in trigger] | CS |

### Signal detail
Expand the highest-risk signals below the table.

#### Signal 1: [Signal]
- **What buyers said (verbatim):** "[Exact quote]" — *[Role]*, [Source ID]
- **What it looks like in the data:** [Usage pattern, ticket theme, or explicit statement]
- **Why it's a churn risk:** [The mechanism — what happens if this continues]
- **Time window:** [How long before this becomes a lost account]
- **Who should act:** [CS / PMM / Product — and on what trigger]

---

## Observation vs. interpretation summary
Required. If any row above is unlabeled, fix it before finishing.

- **Observations (buyer-stated):** [N] triggers, [N] churn signals
- **Interpretations (`[PMM RECOMMENDATION]`):** [N] triggers, [N] churn signals — list them
- **Unlabeled rows:** [Should be 0. If not, list and fix.]

## Coverage check
- **Buying triggers with no matching account in the batch:** [e.g., "no expansion triggers observed — batch was all prospects"]
- **Churn signals from churned accounts only:** [If all churn signals come from one stage, say so — it limits generalization]
- **Contradictions:** [A trigger that accelerated one deal and delayed another? Say so — label it conditional.]
- **Personas missing:** [e.g., "no economic-buyer language on triggers — all operator-sourced"]

## Workarounds inventory
Every workaround named in the sources, pulled out of the pain clusters. These are churn signals even when the customer sounds polite.

- **Workaround:** [e.g., "Exporting to CSV to get sign-off"] — Account [A#], Source [S#] — *Currently filed as:* [Pain cluster / churn signal / both]
- **Workaround:** [e.g., "Maintaining a side spreadsheet for audit trail"] — Account [A#], Source [S#] — *Currently filed as:* [where]
