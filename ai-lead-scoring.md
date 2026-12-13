# AI layer: cleaning and scoring leads

Two jobs, both small, both done with a prompt and a review step. No model writes to the CRM without a person accepting the change.

## Job 1 — Clean the lead text

Lead notes arrive as fragments from WhatsApp and call centre sheets. The cleaning step turns a fragment into a structured record.

Input: raw note plus the source and campaign name.
Output: project interest, budget range, timeline, decision-maker, and a one-line summary.

Prompt shape:

```
You are cleaning a real-estate lead note for a Cairo developer.
Return JSON only, with these keys: project_interest, budget_range, timeline,
decision_maker, summary, missing_info.
Use only what the note says. If a field is not stated, return "not stated".
Do not guess a budget or a timeline. Keep the summary under 25 words.
Note: {{raw_note}}
Source: {{source}} / {{campaign}}
```

Review step: rows where `missing_info` is not empty are shown to the salesperson in the app before saving.

## Job 2 — Score intent

A score from 1 to 5 that decides who gets called first when the queue is long.

Signals that raise the score: an explicit budget range, a timeline inside the quarter, a named unit type, a repeat contact, a referral source.
Signals that lower it: no answer to two attempts, "just looking", a budget below the entry price of the project, an out-of-country number with no visit plan.

The scoring prompt returns a score and one sentence of reasoning. The reasoning is shown next to the score in the app, so a salesperson can disagree with it, and the disagreement is recorded. A score nobody can argue with is a score nobody trusts.

## Guardrails

- The model never sends anything to a lead. It only labels rows for a person.
- Scores are recomputed on new activity, not on a timer, so the number always reflects the last real interaction.
- Every scored row keeps the model's reasoning, so a bad score can be traced later.
- No personal data leaves the workbook except the single lead note being cleaned.
