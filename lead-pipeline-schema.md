# Lead pipeline schema

Five sheets in one workbook. Four hold data, one holds lookup lists so the dropdowns stay clean.

## 1. Leads

One row per lead. This is the only place a lead is created.

| Column | Type | Notes |
|---|---|---|
| Lead ID | text | Generated: source prefix + running number |
| Created at | datetime | Set by the intake form, not typed |
| Name | text | |
| Phone | text | Normalised to one format before saving |
| Source | list | From Lookups: Meta, Google, WhatsApp, walk-in, referral, call centre |
| Campaign | text | Campaign or ad set name, empty for organic |
| Project interest | list | From Lookups |
| Budget range | list | From Lookups |
| Stage | list | From Lookups (see stage model below) |
| Owner | list | Salesperson assigned |
| First contact at | datetime | Stamped by the first logged call |
| Last activity at | datetime | Stamped by every logged activity |
| Next action date | date | Required whenever stage is not Closed |
| Intent score | number | Written by the AI scoring step |
| Notes | long text | Free text, the only place for context |

Rules: a lead cannot be saved without Phone, Source, Owner, and Next action date. Stage is never edited by hand to "Closed" without a matching activity row.

## 2. Activities

One row per interaction. Append only.

| Column | Type | Notes |
|---|---|---|
| Activity ID | text | |
| Lead ID | ref | Links to Leads |
| Date | datetime | |
| Type | list | Call, WhatsApp, Meeting, Site visit, Note |
| Outcome | list | No answer, Answered, Interested, Not interested, Follow-up booked |
| Summary | long text | Two lines max, what was said and what happens next |
| By | list | Salesperson |

## 3. Deals

Created only when a lead reaches Negotiation.

| Column | Type | Notes |
|---|---|---|
| Deal ID | text | |
| Lead ID | ref | |
| Unit | text | Unit code, not a client name |
| Value | number | Deal value as agreed internally |
| Stage | list | Reservation, Contract, Closed won, Closed lost |
| Expected close | date | |
| Owner | list | |

## 4. Sources

One row per source and month, filled by marketing: spend, leads delivered, and the cost per lead that follows from them. This is what makes conversion by source possible later.

## 5. Lookups

The controlled lists: stages, sources, activity types, outcomes, owners, projects, budget ranges. Adding a value here is the only way to add an option anywhere else.

## Stage model

1. **New** — created, nobody has called yet.
2. **Contacted** — first call logged, outcome recorded.
3. **Qualified** — budget, timeline, and decision-maker confirmed.
4. **Viewing** — site visit booked or done.
5. **Negotiation** — a unit is being discussed; a row appears in Deals.
6. **Closed won** / **Closed lost** — always with a reason in the last activity summary.

Stages only move forward, except Qualified back to Contacted when the qualification turns out to be wrong, and that move needs a note.

## Why the schema looks like this

- Stage is a list, not free text, so the dashboard can group it.
- First contact and last activity are stamped automatically, so "how fast did we call" is a fact, not a memory.
- Activities are append-only, so the history of a lead cannot be rewritten.
- Deals live separately from Leads, so a lead that buys twice does not corrupt the funnel counts.
