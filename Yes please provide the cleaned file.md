<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Yes please provide the cleaned file

Here is a **cleaned n8n workflow JSON** you can import directly, with comments and extra noise stripped out and all placeholders clearly marked in all caps. It follows the pattern of querying jobs with your badge, pulling `jobactivity` for scheduled bookings, checking `activity_was_scheduled == 1` and `start_date` exactly 2 days out, then emailing your office, adding a job note, and removing the badge. ServiceM8 exposes scheduling data via `jobactivity` and supports job/badge updates through its REST API, and n8n’s ServiceM8 integration can add notes to jobs.[^1][^2][^3][^4][^5]

```json
{
  "name": "ServiceM8 - 2 Day Pre-Call Reminder",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "cronExpression",
              "expression": "0 6 * * *"
            }
          ]
        }
      },
      "id": "schedule-trigger",
      "name": "Daily 6AM Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [200, 300]
    },
    {
      "parameters": {
        "method": "GET",
        "url": "https://api.servicem8.com/api_1.0/job.json",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "$filter",
              "value": "active eq 1"
            }
          ]
        },
        "options": {}
      },
      "id": "get-jobs",
      "name": "Get Active Jobs",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [420, 300],
      "credentials": {
        "httpBasicAuth": {
          "id": "REPLACE_WITH_SERVICEM8_HTTP_CREDENTIAL_ID",
          "name": "ServiceM8 API (HTTP Basic or OAuth)"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const BADGE_UUID = 'REPLACE_WITH_BADGE_UUID';\nconst jobs = $input.all();\nconst out = [];\nfor (const item of jobs) {\n  const j = item.json;\n  let badges = j.badges;\n  if (typeof badges === 'string') {\n    try { badges = JSON.parse(badges); } catch(e) { badges = []; }\n  }\n  if (Array.isArray(badges) && badges.includes(BADGE_UUID)) {\n    out.push({ json: j });\n  }\n}\nreturn out;"
      },
      "id": "filter-badge",
      "name": "Keep Jobs With Badge",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [640, 300]
    },
    {
      "parameters": {
        "batchSize": 1,
        "options": {}
      },
      "id": "split-batches",
      "name": "Loop Jobs",
      "type": "n8n-nodes-base.splitInBatches",
      "typeVersion": 3,
      "position": [860, 300]
    },
    {
      "parameters": {
        "method": "GET",
        "url": "=https://api.servicem8.com/api_1.0/jobactivity.json",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "$filter",
              "value": "=job_uuid eq '{{$json[\"uuid\"]}}'"
            }
          ]
        },
        "options": {}
      },
      "id": "get-job-activity",
      "name": "Get Job Activity",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [1080, 300],
      "credentials": {
        "httpBasicAuth": {
          "id": "REPLACE_WITH_SERVICEM8_HTTP_CREDENTIAL_ID",
          "name": "ServiceM8 API (HTTP Basic or OAuth)"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const activities = $input.all().map(i => i.json);\nconst scheduled = activities\n  .filter(a => String(a.activity_was_scheduled) === '1' && a.start_date)\n  .sort((a,b) => new Date(b.start_date) - new Date(a.start_date))[^0];\nif (!scheduled) return [];\nconst now = new Date();\nnow.setHours(0,0,0,0);\nconst target = new Date(now);\ntarget.setDate(target.getDate() + 2);\nconst start = new Date(scheduled.start_date);\nstart.setHours(0,0,0,0);\nconst sendReminder = start.getTime() === target.getTime();\nreturn [{ json: { ...$('Loop Jobs').item.json, scheduled_start: scheduled.start_date, scheduled_end: scheduled.end_date, sendReminder } }];"
      },
      "id": "check-date",
      "name": "Check 2 Days Prior",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1300, 300]
    },
    {
      "parameters": {
        "conditions": {
          "boolean": [
            {
              "value1": "={{$json[\"sendReminder\"]}}",
              "value2": true
            }
          ]
        }
      },
      "id": "if-send",
      "name": "Is Reminder Due?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [1520, 300]
    },
    {
      "parameters": {
        "fromEmail": "REPLACE_WITH_FROM_EMAIL",
        "toEmail": "REPLACE_WITH_TEAM_EMAIL",
        "subject": "=Call client today - Job {{$json[\"generated_job_id\"] || $json[\"uuid\"]}} booked in 2 days",
        "emailType": "text",
        "message": "=Please call this client today.\\n\\nJob: {{$json[\"generated_job_id\"] || \"N/A\"}}\\nDescription: {{$json[\"job_description\"] || \"N/A\"}}\\nAddress: {{$json[\"job_address\"] || \"N/A\"}}\\nScheduled Start: {{$json[\"scheduled_start\"]}}\\nPhone: {{$json[\"phone1\"] || $json[\"phone\"] || \"Check ServiceM8 contact\"}}\\n\\nReason: This job has the 'Call Client 2 Days Prior' badge."
      },
      "id": "send-email",
      "name": "Email Office",
      "type": "n8n-nodes-base.emailSend",
      "typeVersion": 2.1,
      "position": [1740, 220],
      "credentials": {
        "smtp": {
          "id": "REPLACE_WITH_SMTP_CREDENTIAL_ID",
          "name": "SMTP account"
        }
      }
    },
    {
      "parameters": {
        "resource": "job",
        "operation": "addNote",
        "jobId": "={{$json[\"uuid\"]}}",
        "note": "=2-day client call reminder sent to office on {{$now}}."
      },
      "id": "add-job-note",
      "name": "Add Note To Job",
      "type": "n8n-nodes-servicem8.serviceM8",
      "typeVersion": 1,
      "position": [1740, 380],
      "credentials": {
        "serviceM8OAuth2Api": {
          "id": "REPLACE_WITH_SERVICEM8_OAUTH_CREDENTIAL_ID",
          "name": "ServiceM8 OAuth2"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=https://api.servicem8.com/api_1.0/job/{{$json[\"uuid\"]}}.json",
        "sendBody": true,
        "contentType": "json",
        "specifyBody": "json",
        "jsonBody": "={{ { badges: JSON.stringify((Array.isArray($json.badges) ? $json.badges : JSON.parse($json.badges || '[]')).filter(b => b !== 'REPLACE_WITH_BADGE_UUID')) } }}"
      },
      "id": "remove-badge",
      "name": "Remove Badge",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [1960, 300],
      "credentials": {
        "httpBasicAuth": {
          "id": "REPLACE_WITH_SERVICEM8_HTTP_CREDENTIAL_ID",
          "name": "ServiceM8 API (HTTP Basic or OAuth)"
        }
      }
    }
  ],
  "connections": {
    "Daily 6AM Trigger": {
      "main": [
        [
          {
            "node": "Get Active Jobs",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Get Active Jobs": {
      "main": [
        [
          {
            "node": "Keep Jobs With Badge",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Keep Jobs With Badge": {
      "main": [
        [
          {
            "node": "Loop Jobs",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Loop Jobs": {
      "main": [
        [
          {
            "node": "Get Job Activity",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Get Job Activity": {
      "main": [
        [
          {
            "node": "Check 2 Days Prior",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Check 2 Days Prior": {
      "main": [
        [
          {
            "node": "Is Reminder Due?",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Is Reminder Due?": {
      "main": [
        [
          {
            "node": "Email Office",
            "type": "main",
            "index": 0
          },
          {
            "node": "Add Note To Job",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Email Office": {
      "main": [
        [
          {
            "node": "Remove Badge",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Add Note To Job": {
      "main": [
        [
          {
            "node": "Remove Badge",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {},
  "versionId": "precall-reminder-v1-clean"
}
```


### What you need to plug in

- `REPLACE_WITH_BADGE_UUID`: your “Call Client 2 Days Prior” badge UUID. Jobs reference badges via badge UUIDs, and job/badge relationships can be created or removed via the API.[^6][^4]
- `REPLACE_WITH_SERVICEM8_HTTP_CREDENTIAL_ID`: your HTTP credentials for ServiceM8 (either API key-style or OAuth token, depending on how you’ve set n8n up).[^7][^5]
- `REPLACE_WITH_SERVICEM8_OAUTH_CREDENTIAL_ID`: the n8n ServiceM8 OAuth credential ID for the ServiceM8 node that adds a job note.[^8][^5]
- `REPLACE_WITH_FROM_EMAIL` / `REPLACE_WITH_TEAM_EMAIL` / `REPLACE_WITH_SMTP_CREDENTIAL_ID`: your SMTP details for the internal notification email.

This JSON assumes:

- You are happy to remove the badge after the first reminder so you do not get duplicates.
- Scheduled bookings are represented in `jobactivity` with `activity_was_scheduled == 1` and `start_date`, which is consistent with ServiceM8’s scheduling API behaviour.[^9][^2]

Once imported, I’d run a manual execution filtered down to one known test job to confirm the `badges` property shape and that `start_date` lines up with what you see on the Dispatch Board.[^10][^9]

Do you want a second variant that leaves the badge in place and instead adds a separate “Reminder Sent” badge so you can report on how many pre-calls are being done?
<span style="display:none">[^11][^12][^13][^14][^15][^16][^17][^18]</span>

<div align="center">⁂</div>

[^1]: https://community.servicem8.com/t/accessing-outbound-sms-message-body-for-specific-job-uuids-crm-sync/1054

[^2]: https://stackoverflow.com/questions/77153919/servicem8-api-endpoints-for-job-duration-and-booking-datetime

[^3]: https://developer.servicem8.com/reference/getjobactivities

[^4]: https://developer.servicem8.com/reference/updatejobs

[^5]: https://n8n.io/integrations/servicem8/

[^6]: https://stackoverflow.com/questions/79579874/badge-creation-in-the-sm8-using-api

[^7]: https://developer.servicem8.com/docs/authentication

[^8]: https://www.youtube.com/watch?v=ss4lbVSbRmk

[^9]: https://stackoverflow.com/questions/44401841/servicem8-api-staff-jobs-are-scheduled-to

[^10]: https://support.servicem8.com/help-center/desktop/basics/new-to-servicem8-start-with-a-job-walkthrough

[^11]: https://docs.n8n.io/workflows/components/nodes/

[^12]: https://stackoverflow.com/questions/43289435/servicem8-and-webhooks

[^13]: https://docs.n8n.io/workflows/components/sticky-notes/

[^14]: https://developer.servicem8.com/reference/createjobs

[^15]: https://stackoverflow.com/questions/37865119/servicem8-create-new-job-via-api

[^16]: https://community.n8n.io/t/servicem8-job-creation-issue/227676

[^17]: https://support.winktoolbox.com/portal/en/kb/articles/what-are-the-various-servicem8-date-fields

[^18]: https://dev.to/youvandraf/how-to-create-well-documentation-in-n8n-2c3o

