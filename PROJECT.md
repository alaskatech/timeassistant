# VoiceTime — Project Brief

## Objective
Build a mobile-first, voice-driven time tracking and invoicing system for a contractor who needs to capture work immediately, reduce missed billing, and generate invoice drafts reliably.

The user is a worker producing billable hours. The system is the office assistant responsible for capturing time, tracking jobs, adding parts, preparing invoice drafts, and prompting the user when billing activity is stale.

## Core Problem
The current workflow is too manual:

1. Track time in a separate time tracker app.
2. Export the data.
3. Clean it up in a spreadsheet.
4. Re-enter it into QuickBooks or an invoice system.
5. Review invoices before sending.

Because this takes extra effort, completed work can fail to become billed work. The goal is to close that gap.

## Core Product Concept
VoiceTime is a mobile web app that lets the user press a button and speak naturally:

> Jarvis, new job for ABC Company. Wireless install. Start now.

The system should create or identify the customer, create the job, start a timer, and confirm briefly.

Later:

> ABC wireless job completed.

The system stops the timer, calculates actual time, applies the customer billing rule, creates a billable time entry, and confirms the rounded billable amount.

## Platform Requirements
Preferred stack:

- PHP 8.1
- MySQL 5.7
- Bootstrap 5
- cPanel-compatible hosting

Acceptable alternative:

- AWS, VPS, or other hosted environment if required for reliable AI voice, background jobs, or queues.

The system should be web-based and usable from a phone while on the road.

## Primary Features

### Mobile Web App
- Phone-first layout.
- Large voice/action button.
- Dashboard showing active jobs, unbilled work, invoice drafts, and stale items.
- Simple navigation.
- No placeholder UI.

### Customers
- Create, read, update, delete customers.
- Store default hourly rate.
- Store contracted/non-contracted billing rule.
- Store default billing increment.
- Store address, phone, email, and notes.

### Jobs
- Create jobs tied to customers.
- Start and stop active job timers.
- Track job status: active, completed, billed, archived.
- Allow address to be unknown at creation and filled later.

### Time Entries
- Store actual start and stop timestamps.
- Calculate actual minutes.
- Calculate billable minutes.
- Support manual adjustment with audit note.
- Track status: unbilled, invoiced, paid.

### Billing Rules
Per-customer billing rules must support:

- Contracted customer: bill in 30-minute increments.
- Non-contracted customer: bill in 60-minute increments.
- Optional minimum billable time.
- Optional customer-specific hourly rate.
- Optional job-specific override.

### Parts and Materials
Parts are billed at current cost plus 25% markup.

The system should:

- Accept part entries by voice or form.
- Search known part history first.
- Store part number, vendor, unit cost, markup, and billable price.
- Apply 25% markup automatically.
- Ask the user for the cost if no reliable price is known.
- Never invent a part price.

### Invoices
- Generate draft invoices from unbilled time and parts.
- Group invoice drafts by customer.
- Show all invoice lines before approval.
- User must review before sending/exporting.
- Nothing sends automatically.

### Payments
- Record payments against invoices.
- Support partial payments.
- Calculate invoice balance.
- Track paid, partial, unpaid, and overdue status.

### Proactive Assistant / Dead Sensor Logic
The system should monitor for stale conditions:

- No time entries in several days.
- Jobs left running too long.
- Unbilled work older than a threshold.
- No invoices generated recently.
- Month-end billing cycle due.

Example prompt:

> You have 6 unbilled jobs and no invoices have gone out this week. Want me to prepare draft invoices?

## AI Assistant Concept
The AI assistant should behave like an office assistant.

It should:

- Convert speech into structured commands.
- Ask short follow-up questions only when required.
- Start jobs.
- Stop jobs.
- Add parts.
- Prepare invoice drafts.
- Identify missing information.
- Prompt the user when billing is falling behind.

It must not:

- Guess financial values.
- Send invoices without approval.
- Delete records without confirmation.
- Invent parts, rates, prices, addresses, or hours.

## MVP Definition of Done
The MVP is done when:

- Mobile UI works on phone.
- User can create/edit/delete customers.
- User can create jobs.
- User can start and stop a job timer.
- Actual time calculates correctly.
- Billable rounded time calculates correctly.
- User can add parts with 25% markup.
- User can create invoice drafts from unbilled items.
- User can record payments.
- Invoice balance calculates correctly.
- All pages load without PHP errors.
- No placeholder UI.
- No TODO comments.
- Works on PHP 8.1 + MySQL 5.7.

## Recommended Build Phases

### Phase 1 — Core System
Build the app without AI first:

- Customers
- Jobs
- Timers
- Time entries
- Parts
- Invoice drafts
- Payments
- Balance calculations

### Phase 2 — AI Voice Layer
Add speech-driven command intake:

- Voice input
- Command parsing
- Follow-up questions
- Structured action execution

### Phase 3 — Proactive Agent
Add assistant behavior:

- Stale work reminders
- Open timer warnings
- Monthly invoice prompts
- Aging reports

### Phase 4 — QuickBooks Integration
If practical:

- Sync customers
- Push invoices
- Record payments

Fallback:

- Export CSV/PDF for manual QuickBooks entry.
