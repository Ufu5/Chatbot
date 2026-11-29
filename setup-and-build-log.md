# Setup & Build Log — Izix Triage Chatbot

This log captures the setup process, design choices, and step-by-step milestones taken to build and refine the Izix customer support chatbot.

## Step 1: Establish Triage-First Response Strategy
- Adopted an **"ask first, prescribe second"** approach so users—especially drivers stuck at a gate or locked out of their account—get a short, targeted diagnostic question before long troubleshooting checklists or policy caveats.
- Focused initial triage on narrowing down **access method** (mobile app remote, ANPR license plate, visitor pass/booking, keypad code) and **specific error or goal** before offering targeted checks.

## Step 2: Build Modular RAG Knowledge Base (`WF-01`–`WF-08`)
- Split support guidance into single-issue chunks (`WF-01` through `WF-08`) to keep retrieval focused and prevent unrelated workflows from mixing:
  - `WF-01`: Urgent Gate Not Opening — Initial Triage
  - `WF-02`: App Remote — "Too Far From Gate" or Missing Remote
  - `WF-03`: ANPR License Plate Not Opening Gate
  - `WF-04`: Visitor Access, Keypad Code & Missing Bookings
  - `WF-05`: Login Errors, Missing Reset Email & SSO
  - `WF-06`: Expired or Invalid Invitation Link
  - `WF-07`: Spot Releases, Booking Cancellations & Profile Updates
  - `WF-08`: Izix Credits & Wallet Top-Ups
- Standardized chunks around **Topic**, **Trigger**, **Triage question**, **Action**, and **Escalate if**.

## Step 3: Refine Real Sample Exchanges
- **Gate entry:** Prioritized asking the access method and error message first, then branching into quick checks (such as GPS/Precise Location, active booking/access rights, ANPR plate setup, or visitor confirmation links).
- **Login & SSO:** Moved error/sign-in method questions ahead of long login explanations, checking SSO vs. standard login/reset emails, and avoiding unverified app-version menu paths.
- **Cancel reservation / spot release:** Kept a helpful triage question while removing heavy conditional policy caveats upfront, pointing users to **My accesses** first and escalating to their organization's parking/office administrator when self-service isn't available.

## Step 4: Set Up Repository Hygiene & Templates
- Initialized the project structure with `.gitignore`, `.env.example`, `README.md`, and `docs/setup-and-build-log.md`.
- Kept real credentials and tokens out of version control by storing live secrets in a local `.env` file while committing only `.env.example` placeholders and documentation.

## Step 5: Refine System Prompt, Opening & AI Disclosure
- Structured system instructions to enforce **RAG-only grounding** (no guessing or inventing details from general model knowledge), clear privacy guardrails (never asking for passwords or payment card details), concise empathetic tone, and helpful follow-up suggestions.
- Enforced a mandatory opening pattern that starts with `"Hello"` and clearly states that the bot is an **AI feature and can make mistakes**.

## Step 6: Design CRM Schema & Botpress Escalation Workflow
- Modeled CRM tracking across **Customer / Parker Profile**, **Support / Triage Ticket** (including fields such as `Date`, `TicketId`, `Access method`, `Priority`, user email, symptom/error, and steps tried), and **Chatbot Interaction Log**.
- Linked Notion to the Knowledge Base and structured the Botpress canvas around:
  - `Start` -> `AutonomousNode` (equipped with **Search Knowledge** and supporting workflow/tool actions, using exit conditions such as `needs_admin_or_support === true`) -> `Escalation` (`Escalate_to_Notion_CRM` with database lookup, `CRMdata` capture, Notion ticket creation, and user confirmation) -> `End`.

## Next Milestones
1. Complete the `Escalation` node so captured `CRMdata` creates a Notion CRM ticket and confirms next steps (parking/office administrator vs. `support@izix.eu`) to the user.
2. Test end-to-end triage and handoff flows across gate entry, login/SSO, booking/spot release, and missing-KB scenarios.
3. Commit incremental changes to GitHub and tag milestones as each stage is verified.
