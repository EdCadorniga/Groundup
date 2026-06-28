# Project Plan

## Objective
Create a ServiceM8 + n8n reminder workflow for GroundUp that notifies the internal team when a job tagged with `Call Client 2 Days Prior` is scheduled exactly 2 days ahead.

## Step-by-Step Plan

### 1. Confirm the operating assumptions
- Use ServiceM8 badges as the control flag for reminder eligibility
- Use n8n for daily polling and notification logic
- Keep the workflow name prefixed with `GROUNDUP_`
- Confirm whether the reminder should be sent by email, Teams, Slack, or another internal channel

### 2. Validate the ServiceM8 data model
- Confirm which ServiceM8 field or endpoint exposes the scheduled booking date
- Confirm how badges are represented on jobs in the API response
- Confirm the API method for writing a job note
- Confirm the correct method for clearing or replacing a badge after the reminder is sent
- Build in a 150 ms delay between each ServiceM8 API request made during workflow execution

### 2b. Define the deduplication store
- Use Postgres as the reminder-state store
- Create a dedicated schema for GroundUp automation state
- Create tables to record processed jobs, reminder timestamps, and the booking date that was evaluated
- Reuse the n8n credential named `Postgres account` (`https://automation.katwillservices.com.au/home/credentials/G7OkQFeCA5TcNofu`)
- Decide whether the dedupe key should be job UUID only or job UUID plus scheduled date

### 3. Design the n8n workflow
- Add a daily Schedule Trigger
- Fetch active ServiceM8 jobs
- Filter to jobs carrying the `Call Client 2 Days Prior` badge
- For each matching job, fetch activity or scheduling data
- Compare the scheduled booking date to today plus 2 days
- Branch only when the reminder is due
- Send the internal reminder
- Add a job note
- Remove or replace the badge to prevent duplicates

### 4. Build the workflow in n8n-katwill
- Create the workflow in the `https://automation.katwillservices.com.au` instance
- Name it with the `GROUNDUP_` prefix
- Use credentials stored in n8n, not hard-coded secrets
- Keep the workflow inactive until validation is complete

### 5. Test with one known job
- Pick a single test job with the badge applied
- Verify the API returns the expected scheduled date field
- Confirm the reminder fires only when the date is exactly 2 days away
- Confirm the note is written back to ServiceM8
- Confirm the badge cleanup behavior works as expected

### 6. Harden against duplicate reminders
- Make the workflow idempotent
- Write reminder-state rows to Postgres after a successful send
- Decide whether the badge should be removed, replaced, or left in place
- Use the database record, not the ServiceM8 job record, as the dedupe source of truth
- Keep the per-request delay in place even after the workflow is optimized

### 7. Review and release
- Re-check the workflow against the original business rule
- Validate the naming convention and notification content
- Enable the workflow only after a manual test passes
- Document the final behavior for the team

## Acceptance Criteria
- A job with the badge triggers a reminder exactly 2 days before its scheduled date
- The reminder is sent once per job
- The job receives a note or other audit trail entry
- The workflow name starts with `GROUNDUP_`
- The workflow is documented well enough for another agent to maintain it

## Decisions (Confirmed)

| Question | Decision |
|---|---|
| Notification channel | **Email** (internal team inbox) |
| Badge after sending | **Replace** with a "Reminder Sent" badge (reporting visibility) |
| Reschedule handling | **Yes** — track evaluated booking date in Postgres; re-trigger if date changes |
| Scope | **Single company** (GroundUp), one dedicated workflow |
