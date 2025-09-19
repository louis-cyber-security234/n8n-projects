# AI Agent – n8n Project

> Build an AI workflow that turns plain‑English messages into real Google Calendar events using **n8n** + **OpenAI Chat Model**, with availability checks and timezone‑safe scheduling.

**Access the project**: [Open the PDF guide](https://github.com/louis-cyber-security234/n8n-projects/blob/main/legendary-ai-agent-nocode.pdf)

---

## What this workflow does
- Parses natural‑language requests like *“Coffee with John next Wednesday 9am”*.
- Extracts structured fields: `start_time`, `end_time`, `summary`.
- Checks calendar availability before creating the event.
- Creates a Google Calendar event with correct timezone handling.
- Logs each step for easy debugging in n8n.

## Tools and nodes
- **n8n**: Chat trigger or manual chat input, **AI Agent**, **OpenAI Chat Model**, **Google Calendar** (Check Availability, Create Event).
- **Credentials**: Google OAuth2 stored in n8n Credentials. OpenAI via n8n Chat Model credits or your API key.

## Setup (quick)
1. **Trigger**: Use *On chat message* for testing. Alternatives: Webhook, Schedule, app events.
2. **AI Agent**:
   - Set *System Message* to **Expression** (not Fixed).
   - Include a live timestamp and timezone so “tomorrow” resolves correctly.
   - Example snippet:  
     ```txt
     You are a calendar assistant. Today is {{$now.setZone('Europe/London').toISO()}}.
     Parse the user request and output JSON fields: start_time (ISO), end_time (ISO), summary.
     Check availability before creating. If fields are missing, ask a clarifying question.
     ```
3. **Google Calendar** node:
   - **Start**: `{{ $fromAI('start_time') }}`
   - **End**: `{{ $fromAI('end_time') }}`
   - **Summary**: `{{ $fromAI('summary') || 'Meeting' }}`
   - Recommended: use a dedicated **test calendar**.
4. **Availability check**: Use *Check Availability/Free-Busy* before *Create Event*.
5. **Test**: “Coffee with John next Wednesday 9am” → event appears at the correct time.

## Troubleshooting
- If events default to “now”, the Calendar node likely received empty inputs. Re‑bind fields with `$fromAI(...)` and re‑run.
- If dates land in the wrong year/day, ensure the System Message is **Expression** and uses `{{$now.setZone('Europe/London')}}`.
- Inspect **AI Agent** and **Calendar** logs in order to see what was parsed and passed.

## Security best practice
- Limit Google access to the needed account and a test calendar.
- Store creds in **n8n Credentials**, not inline in nodes.
- Revoke credentials when finished: Google Account → Security → Third‑party access.

## Example phrases
- “Lunch with Sarah tomorrow 13:30 for 60 mins”
- “Team stand‑up Monday 09:00”
- “Move my dentist appointment to next Friday 11:15”

## Project link
**Access the project**: [Open the PDF guide](https://github.com/louis-cyber-security234/n8n-projects/blob/main/legendary-ai-agent-nocode.pdf)

---

**Author**: Louis Moyo  
**Notes**: Built as a practical intro to designing reliable AI+automation in n8n, with agent→tool handoff, `$fromAI(...)` mapping, and ISO‑8601 time handling.
# n8n-projects
