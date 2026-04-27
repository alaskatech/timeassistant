# Codex Task — Build VoiceTime Phase 1

## Task
Build Phase 1 of VoiceTime: a mobile-first web app for customers, jobs, timers, time entries, parts, invoice drafts, payments, and balance calculation.

Do not build the AI voice layer yet. Prepare clean hooks/actions so AI can be added later.

## Stack
- PHP 8.1
- MySQL 5.7
- Bootstrap 5
- cPanel-friendly
- No Laravel unless explicitly approved
- Use prepared statements
- Use plain PHP structure that can run on shared hosting

## Required Pages

### Dashboard
- Active jobs
- Unbilled work summary
- Draft invoice count
- Recent activity

### Customers
- List customers
- Create customer
- Edit customer
- View customer
- Delete/deactivate customer

### Jobs
- List jobs
- Create job
- View job
- Edit job
- Start timer
- Stop timer
- Add manual time
- Add part

### Invoices
- List invoices
- Create draft invoices from unbilled items
- View invoice
- Review draft
- Approve invoice
- Record payment

### Payments
- Add payment against invoice
- Show payment history

## Required Calculations

### Time
- Store start and end timestamps.
- Calculate actual minutes.
- Round billable minutes up based on customer billing increment.
- Support 30-minute and 60-minute billing increments.

### Parts
- Unit cost plus 25% markup.
- Store unit cost, markup percent, billable unit price, and total billable.

### Invoices
- Generate invoice lines from unbilled time and parts.
- Recalculate subtotal, tax, total, and balance.
- Payment reduces balance.

## Required Database
Create a full SQL schema file.

## Required Deliverables
- Full source code
- SQL schema
- Setup instructions
- Sample data
- Changelog

## Definition of Done
- App installs cleanly on PHP 8.1 + MySQL 5.7.
- All pages load without PHP errors.
- User can create a customer.
- User can create a job.
- User can start and stop a job timer.
- Time calculates correctly.
- Billing rounding calculates correctly.
- User can add parts with 25% markup.
- User can generate invoice drafts.
- User can review invoice drafts.
- User can record payments.
- Invoice balance calculates correctly.
- No placeholder UI.
- No TODOs.

## Important Instruction
Build the core app first. Do not attempt OpenAI integration in Phase 1. The app should expose clean PHP functions/actions that future AI command parsing can call.
