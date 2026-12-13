# AppSheet app design

The sales team works from a phone, in Arabic and English, often with one hand. The app is built around three screens, not around the spreadsheet.

## Screens

**1. My leads** — a deck view of leads where Owner = the signed-in user, grouped by Stage, sorted by Next action date. Each card shows name, project interest, stage, and days since last activity. Red badge when the next action is overdue.

**2. Lead detail** — the record plus its activity history underneath, newest first. Three buttons on top: Log call, Send WhatsApp, Book viewing. Every button writes an Activities row before it does anything else, so no contact happens without a record.

**3. Add lead** — the intake form. Only the fields needed to start: name, phone, source, project interest, budget range, owner. Everything else is filled by the call.

## Actions

| Action | Where | What it does |
|---|---|---|
| Log call | Lead detail | Creates an Activities row, updates Last activity, requires an outcome and a next action date |
| Book viewing | Lead detail | Creates an activity of type Site visit and moves the stage to Viewing |
| Move stage | Lead detail | Changes Stage with a confirmation, blocked for Closed won/lost without a deal row |
| Reassign | Lead list | Changes Owner, requires a reason in the activity summary |
| Add lead | Home | Opens the intake form |

## Views

- **My leads** — the default view for sales.
- **Uncontacted** — slice of Stage = New, visible to the team lead, sorted oldest first. This is the list that gets worked every morning.
- **Stale** — slice of leads with no activity for more than the follow-up window.
- **My month** — activities by type and outcome for the signed-in user.

## Behaviour rules

- Security filters: a salesperson sees only their own leads; team lead and management see everything.
- Any save on a lead with stage other than Closed requires a Next action date, enforced by a required-if expression, not by habit.
- Phone numbers get a format check before save, because duplicates are the main source of double calls.
- Offline: the app works offline for logging activities and syncs when the connection returns; a salesperson at a site visit usually has no signal.

## What I would not build

- No in-app chat. WhatsApp already owns that, and a second inbox inside the CRM gets ignored.
- No automatic WhatsApp sending. Messages stay human, the CRM only records them.
- No custom CRM dashboard inside AppSheet. Reporting lives in Sheets, where it is easier to change.
