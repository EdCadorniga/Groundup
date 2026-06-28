# ServiceM8 API Reference for GroundUp

## Scope
This reference covers the ServiceM8 endpoints needed for the `GROUNDUP_` pre-call reminder workflow.

The workflow only needs a small slice of the API:
- Jobs
- Job activities / scheduling data
- Notes
- Badges

## API Basics
- Base URL: `https://api.servicem8.com/api_1.0`
- Authentication: API key in `X-Api-Key` header or OAuth, depending on the connection type
- Rate limit in the official docs: 180 requests per minute and 20,000 requests per day
- Pagination: cursor-based, with `cursor=-1` for the first page and `x-next-cursor` for subsequent pages
- Workflow rule: add a minimum 150 ms delay between ServiceM8 API calls

The 150 ms delay is a pacing rule. It does not replace retry logic or rate-limit handling.
It also does not guarantee staying under ServiceM8's published 180 requests per minute limit if a run makes many calls in sequence.

## Endpoint Matrix

### 1. List Jobs
- Method: `GET`
- Path: `/job.json`
- OAuth scope: `read_jobs`
- Use in workflow: find active jobs to inspect for the reminder badge

Request shape:
```json
{
  "query": {
    "cursor": "-1",
    "$filter": "active eq 1"
  }
}
```

Response shape:
```json
[
  {
    "uuid": "string",
    "generated_job_id": "string",
    "status": "Quote | Work Order | Unsuccessful | Completed",
    "date": "YYYY-MM-DD",
    "company_uuid": "uuid",
    "job_address": "string",
    "job_description": "string",
    "badges": "JSON array of badge UUIDs as a string"
  }
]
```

Fields we care about:
- `uuid`
- `generated_job_id`
- `status`
- `date`
- `job_address`
- `job_description`
- `badges`

Notes:
- `badges` is documented as a JSON array of badge UUIDs stored as a string.
- If the job list is large, continue through pagination using `cursor` and `x-next-cursor`.

### 2. Retrieve Job
- Method: `GET`
- Path: `/job/{uuid}.json`
- OAuth scope: `read_jobs`
- Use in workflow: verify a specific job after the list step or re-fetch a record before updating it

Request shape:
```json
{
  "path": {
    "uuid": "job uuid"
  }
}
```

Response shape:
```json
{
  "uuid": "string",
  "generated_job_id": "string",
  "status": "string",
  "date": "YYYY-MM-DD",
  "company_uuid": "uuid",
  "job_address": "string",
  "job_description": "string",
  "badges": "JSON array of badge UUIDs as a string"
}
```

Useful when:
- You want the latest state before removing a badge
- You need the canonical job fields after a list query

### 3. List Job Activities
- Method: `GET`
- Path: `/jobactivity.json`
- OAuth scope: `read_schedule`
- Use in workflow: find the scheduled booking date for a job

Typical request shape:
```json
{
  "query": {
    "cursor": "-1",
    "$filter": "job_uuid eq 'JOB_UUID'"
  }
}
```

Response shape:
```json
[
  {
    "uuid": "string",
    "job_uuid": "uuid",
    "staff_uuid": "uuid",
    "start_date": "YYYY-MM-DD HH:MM:SS",
    "end_date": "YYYY-MM-DD HH:MM:SS",
    "activity_was_scheduled": "string",
    "activity_was_recorded": "string",
    "activity_was_automated": "string",
    "has_been_opened": "string",
    "has_been_opened_timestamp": "YYYY-MM-DD HH:MM:SS"
  }
]
```

Fields we care about:
- `job_uuid`
- `start_date`
- `end_date`
- `activity_was_scheduled`
- `activity_was_recorded`
- `has_been_opened`

Workflow rule:
- Use the scheduled activity where `activity_was_scheduled == 1`
- Compare `start_date` to exactly 2 days from the run date

### 4. Retrieve Job Activity
- Method: `GET`
- Path: `/jobactivity/{uuid}.json`
- OAuth scope: `read_schedule`
- Use in workflow: fetch one known activity record if you already have the activity UUID

Response shape:
```json
{
  "uuid": "string",
  "job_uuid": "uuid",
  "staff_uuid": "uuid",
  "start_date": "YYYY-MM-DD HH:MM:SS",
  "end_date": "YYYY-MM-DD HH:MM:SS",
  "activity_was_scheduled": "string",
  "activity_was_recorded": "string",
  "activity_was_automated": "string",
  "has_been_opened": "string",
  "travel_time_in_seconds": "integer",
  "travel_distance_in_meters": "integer"
}
```

### 5. Create Note
- Method: `POST`
- Path: `/note.json`
- OAuth scope: `publish_job_notes`
- Use in workflow: write an audit trail entry after the reminder is sent

Minimum request body:
```json
{
  "related_object": "job",
  "related_object_uuid": "job uuid",
  "note": "2-day client call reminder sent to office"
}
```

Optional fields:
- `uuid`
- `action_required`
- `action_completed_by_staff_uuid`

Response shape:
```json
{
  "errorCode": 0,
  "message": "OK"
}
```

Notes:
- The docs say the `x-record-uuid` header may contain the new note UUID.
- For this workflow, `related_object` should be `job`.

### 6. List Badges
- Method: `GET`
- Path: `/badge.json`
- OAuth scope: `manage_badges`
- Use in workflow: look up the UUID for the `Call Client 2 Days Prior` badge

Response shape:
```json
[
  {
    "uuid": "string",
    "active": 1,
    "edit_date": "YYYY-MM-DD HH:MM:SS",
    "name": "string",
    "automatically_allocated": "string",
    "file_name": "string",
    "regarding_form_uuid": "uuid",
    "regarding_asset_type_uuid": "uuid"
  }
]
```

Fields we care about:
- `uuid`
- `name`
- `active`

### 7. Create Badge
- Method: `POST`
- Path: `/badge.json`
- OAuth scope: `manage_badges`
- Use in workflow: create the control badge if it does not already exist

Minimum request body:
```json
{
  "name": "Call Client 2 Days Prior"
}
```

Optional fields:
- `uuid`
- `automatically_allocated`
- `file_name`
- `regarding_form_uuid`
- `regarding_asset_type_uuid`

### 8. Update Badge
- Method: `POST`
- Path: `/badge/{uuid}.json`
- OAuth scope: `manage_badges`
- Use in workflow: rename or repurpose an existing badge if needed

Minimum request body:
```json
{
  "name": "Call Client 2 Days Prior"
}
```

### 9. Update Job
- Method: `POST`
- Path: `/job/{uuid}.json`
- OAuth scope: `manage_jobs`
- Use in workflow: remove the reminder badge or write back job fields

Minimum safe request body for badge removal:
```json
{
  "badges": "[\"badge-uuid-1\",\"badge-uuid-2\"]"
}
```

Notes:
- The `badges` field is documented on the Job schema as a JSON array of badge UUIDs stored as a string.
- The API docs reuse the `JobCreate` schema for this endpoint, so test the smallest successful payload in the tenant before relying on partial updates.
- If ServiceM8 rejects a partial update, send the current job fields you are preserving along with the updated `badges` value.

## Recommended Workflow Shapes

### Badge lookup
1. `GET /badge.json`
2. Filter locally for `name == "Call Client 2 Days Prior"`
3. Cache the badge UUID for subsequent calls

### Job scan
1. `GET /job.json?cursor=-1&$filter=active eq 1`
2. Delay 150 ms
3. Paginate with `x-next-cursor` until exhausted
4. Filter jobs that contain the badge UUID in `badges`

### Scheduling check
1. `GET /jobactivity.json?cursor=-1&$filter=job_uuid eq 'JOB_UUID'`
2. Delay 150 ms
3. Pick the scheduled activity where `activity_was_scheduled == 1`
4. Compare `start_date` to `today + 2 days`

### Reminder action
1. `POST /note.json`
2. Delay 150 ms
3. `POST /job/{uuid}.json` to remove or replace the badge

### Deduplication
1. Query Postgres for a prior successful reminder record
2. If found, skip the ServiceM8 calls
3. If not found, send the reminder and write a new dedupe row

## Implementation Notes
- Keep ServiceM8 requests sequential when possible
- Insert a 150 ms pause between every ServiceM8 API call
- Keep deduplication state in Postgres, not in ServiceM8
- If a run may process many jobs, add retry/backoff handling for HTTP 429 responses
- Do not assume the draft workflow JSON is correct without verifying the actual endpoint payloads in the tenant
