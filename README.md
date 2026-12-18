<p align="center">
  <img src="AI_Voice_Lead_Qualification_Agent_Image.jpeg" alt="AI Voice Lead Qualification Agent: Vapi, Twilio, n8n workflow and Airtable lead tracker" width="100%">
</p>

# AI Voice Lead Qualification Agent

An instant speed-to-lead AI voice agent (**Ava**) for Sunvale Solar, a residential solar energy company, that calls every new quote inquiry in under 5 seconds, qualifies homeowners, scores leads, books callback slots, and logs every call to Airtable.

**Case study:** [AI_Voice_Lead_Qualification_Agent_Case_Study_Twilio.pdf](AI_Voice_Lead_Qualification_Agent_Case_Study_Twilio.pdf)

**Status:** Vapi voice agent, live outbound Twilio phone dialing, n8n webhook automation, and Airtable CRM sync are built and ready.

## What it does

1. Trigger an instant outbound phone call via Twilio and Vapi within 5 seconds of a homeowner submitting the quote form.
2. **Qualify:** confirm it is a good time to talk and ask 4 questions one by one (homeownership, roof type, monthly power bill, and installation timeline).
3. **Score and log:** classify every prospect as **Hot**, **Warm**, or **Cold** using deterministic 3-factor criteria, then call `save_lead` to POST 10 structured fields and a call summary to Airtable via n8n.
4. **Hot leads:** alert the sales team immediately, offer two callback time slots on the call, and update the same Airtable row via `book_callback`.
5. Handle edge cases: mid-sentence interruptions (barge-in), polite `do_not_contact` opt-out logging, voicemail/no-answer states, and strict guardrails against quoting prices or savings.

## Architecture
Homeowner submits quote form
|
v
Vapi + Twilio outbound call (< 5 sec)  ->  Ava qualifies & scores (Hot / Warm / Cold)
|-- Tool 1: save_lead ----->  n8n webhook
|                               |-- validate & map score
|                               |-- create/update row (Airtable)
|                               '-- instant alert (Hot leads)
'-- Tool 2: book_callback ->  n8n webhook
'-- update callback_slot in same row


## Tech stack

| Layer | Tool |
|---|---|
| Voice agent | Vapi + OpenAI |
| Outbound telephony | Twilio |
| Automation and webhooks | n8n |
| Data and CRM | Airtable |

## Repository layout

AI_Voice_Lead_Qualification_Agent_Case_Study_Twilio.pdf   2-page project case study & workflow breakdown
AI_Voice_Lead_Qualification_Agent_Image.jpeg              System architecture & portfolio preview image
README.md                                                 Project overview and technical documentation


## Notes

- Calls run over a real outbound Twilio phone number connected to Vapi for live PSTN speed-to-lead dialing.
- Splitting `save_lead` and `book_callback` ensures every lead is scored and logged even if the caller hangs up before choosing a slot, while preventing duplicate Airtable records.

Built by Muhammad Mohsin, AI Automation Engineer.
