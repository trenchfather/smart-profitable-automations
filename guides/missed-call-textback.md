# Missed Call Text-Back Workflow (n8n Template)

## What it does
Receives Twilio (or similar) call status webhook → detects missed call → sends SMS text-back within seconds → logs to Google Sheets → optional Slack alert.

## Why this is profitable
40-60% of unanswered callers call a competitor. Instant text recovers 15-35% more conversions. Sell this for $800–$2,000 setup + retainer.

## Setup (15-20 minutes)
1. Import the JSON into n8n.
2. Add Twilio credentials (Account SID, Auth Token).
3. Configure Twilio phone number → Voice → Call status changes → POST to your n8n webhook URL.
4. Create Google Sheet with columns: timestamp, from, status, message_sent.
5. Add your business name and booking link in the Code node.
6. Activate.

## TCPA / Compliance
Only text numbers that have opted in or are existing customers. Include STOP instructions. This is a template — adapt for your jurisdiction.

## Nodes Overview
- Webhook (POST /missed-call)
- IF (CallStatus == no-answer / busy / failed)
- Code (build SMS text)
- Twilio (send SMS)
- Google Sheets (append log)
- Slack (optional notify)

See the JSON file for the full workflow.
