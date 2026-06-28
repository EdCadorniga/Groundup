# Project Instructions

## Project Summary
This workspace is for designing and documenting a ServiceM8 + n8n automation that sends an internal reminder when a job is scheduled exactly 2 days ahead.

The intended execution target is the `n8n-katwill` instance at `https://automation.katwillservices.com.au`.

## Primary Goal
Build a reliable daily polling workflow that:
- Finds jobs with the custom ServiceM8 badge `Call Client 2 Days Prior`
- Checks the scheduled booking date
- Notifies the internal team by **email** when the date is exactly 2 days away
- Writes back a job note and **replaces** the badge with a "Reminder Sent" badge to prevent duplicates
- Tracks the evaluated booking date in Postgres so a reschedule re-triggers the reminder

## Naming Conventions
- Prefix every workflow name with `GROUNDUP_`
- Use clear, dated names for reminders and maintenance workflows
- Keep badge names human-readable and action-oriented

## Working Assumptions
- ServiceM8 badges are the control flag for jobs that need a pre-call reminder
- n8n is responsible for timing, filtering, notification, and write-back
- Postgres is the deduplication store for reminder state
- The workflow should run once per day rather than waiting for a webhook event
- The workflow should be idempotent or otherwise protected against duplicate reminders

## Implementation Rules
- Prefer daily schedule triggers for date-based reminders
- Treat the ServiceM8 API as the source of truth for job, badge, and scheduling data
- Confirm the actual payload shape before relying on fields like `badges`, `jobactivity`, and `start_date`
- Verify the API method for any badge update or removal before finalizing the workflow
- Add a job note or reminder marker after notification is sent
- Add a minimum 150 ms delay between ServiceM8 API calls made by the workflow
- Treat the 150 ms delay as a pacing rule, not as a substitute for ServiceM8 rate-limit handling
- Use a dedicated Postgres schema/tables for deduplication state rather than storing that state in ServiceM8
- Reuse the existing n8n credential named `Postgres account` for database access (`https://automation.katwillservices.com.au/home/credentials/G7OkQFeCA5TcNofu`)
- **Badge strategy**: replace the "Call Client 2 Days Prior" badge with a "Reminder Sent" badge after the reminder fires
- **Notification channel**: email via SMTP
- **Reschedule handling**: yes — compare the evaluated booking date in Postgres; if the date changed, re-trigger

## Review Notes From the Draft
The provided draft JSON is a useful blueprint, but it is not production-ready as written.

Known issues to fix during implementation:
- The code snippet contains an invalid JavaScript index expression in the activity sort logic
- The split-in-batches loop needs a proper continuation path
- The badge-removal step should be validated against the actual ServiceM8 update method
- The workflow should be tested against one known job before enabling it broadly

## Files In Scope
- `AGENTS.md` - project guidance for future agents
- `PROJECTPLAN.md` - step-by-step implementation plan
- Any future n8n export or workflow spec files added for this automation

## Delivery Standard
- Keep documentation concise and operational
- Prefer explicit assumptions over implied ones
- Call out unknowns before implementation when they affect API behavior or workflow reliability
