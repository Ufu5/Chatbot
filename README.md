# Izix Chatbot

A recall of my first attempt at setting up a triage-first customer support chatbot for **Izix** access management (mobile remote, ANPR license plates, visitor links, keypad codes, bookings, spot releases, login/SSO, invites, and Izix credits). It is worth noting that I used a different vendor with a free plan for demonstration purposes.

## Core Design Principles
- **Triage-first ("ask one targeted question first, prescribe second"):** Avoid dumping long troubleshooting lists when a user is under pressure—especially at a gate or barrier.
- **Modular RAG knowledge base:** Split support guidance into single-issue chunks (`WF-01` through `WF-08`) so retrieval stays focused without mixing unrelated workflows.
- **Clear escalation boundaries:** Separate self-service/app checks from actions that require an organization's parking/office administrator, Izix support, or site/hardware intervention.
- **CRM & handoff tracking:** Log user profiles, ticket status, priority/escalation triggers, and chatbot interaction outcomes across either a Notion database or a coded CRM web app.

## Repository Layout
- `docs/setup-and-build-log.md` — Step-by-step record of how the bot, KB chunks, triage examples, and CRM architecture were developed.
- `kb/` — Modular Markdown chunks (`WF-01`–`WF-08`) ready for RAG ingestion and Notion storage.
- `crm/` — CRM schema notes, handoff payloads, and integration/backend files.
- `.env.example` — Template of environment variables (never commit real secrets).
