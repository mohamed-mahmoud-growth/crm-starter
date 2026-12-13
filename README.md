# crm-starter — real-estate lead pipeline on Google Sheets + AppSheet

A working CRM for a small real-estate sales team that has no CRM. Built with tools a marketing manager already has: Google Sheets for the data, AppSheet for the mobile app the sales team uses, and AI for cleaning and scoring leads.

The point is not the software. The point is that no lead is lost between the ad click and the sales call, and that management can see where leads stop moving.

## The problem it solves

In most small developers, leads arrive from Meta campaigns into a WhatsApp inbox or a spreadsheet per salesperson. Nobody knows:

- which leads were contacted and which were never touched,
- how long a lead sat before the first call,
- which source produces the deals rather than the noise,
- what the sales team actually did on a lead.

This CRM fixes those four things with a shared pipeline, a required activity log, and a follow-up rule that flags stale leads.

## Contents

- `lead-pipeline-schema.md` — the sheets, the columns, and the stage model.
- `appsheet-app-design.md` — the mobile app the sales team uses: screens, actions, views.
- `follow-up-rules.md` — the rules that keep the pipeline honest (first-call window, stale flags, reassignment).
- `ai-lead-scoring.md` — prompts and logic for cleaning lead text and scoring leads by intent.
- `sample-leads.csv` — dummy rows showing the shape of the data.

## Who uses what

- **Marketing** owns source, campaign, budget, and cost per lead.
- **Sales** owns stage, next action, and the activity log.
- **Management** owns the dashboard: leads per stage, first-call time, conversion by source.

## Notes

- All sample data in this repository is dummy. No client, company, or campaign data is published.
- The structure is generic on purpose: it fits a developer selling residential or commercial units with a sales team of three to fifteen people.
