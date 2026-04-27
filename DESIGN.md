# VoiceTime — Design Specification

## Design Goal
The app must be fast, phone-friendly, and simple enough to use from the road.

The primary action is not typing. The primary action is opening the app, pressing a large button, and speaking.

## Visual Style
- Bootstrap 5.
- Clean admin dashboard style.
- Large touch targets.
- Minimal clutter.
- Cards for major status areas.
- Tables only where needed.
- Mobile-first responsive layout.

## Main Navigation
Bottom navigation on mobile:

1. Home
2. Jobs
3. Invoices
4. Customers
5. More

Desktop/tablet may use a sidebar.

## Home Dashboard
Purpose: show what needs attention immediately.

Sections:

### Voice Action Card
Large centered button:

- Label: `Talk to Jarvis`
- Secondary action: `Type Command`

Below button:

- Last command summary.
- Current status.

### Active Jobs Card
Shows currently running jobs.

Fields:

- Customer
- Job name
- Started time
- Elapsed time
- Stop button

If no active jobs:

> No active jobs running.

### Billing Attention Card
Shows stale billing items:

- Unbilled jobs count
- Unbilled total estimate
- Oldest unbilled item
- Draft invoices waiting review

Primary button:

- `Prepare Draft Invoices`

### Recent Activity Card
Shows latest time entries, parts, payments, and invoices.

## Jobs Page
Purpose: manage work before it becomes an invoice.

Views:

- Active jobs
- Completed/unbilled jobs
- Billed jobs

Each job card/table row should show:

- Customer
- Job name
- Status
- Time total
- Parts total
- Billable amount estimate

Actions:

- View
- Start timer
- Stop timer
- Add time
- Add part
- Mark complete

## Job Detail Page
Sections:

### Job Header
- Customer
- Job name
- Address
- Status
- Created date
- Completed date

### Timer Panel
If active:

- Started at
- Elapsed time
- Stop button

If inactive:

- Start timer button
- Add manual time button

### Time Entries
Table:

- Date
- Start
- End
- Actual time
- Billable time
- Description
- Status

### Parts
Table:

- Part
- Part number
- Qty
- Unit cost
- Markup
- Billable total

### Invoice Status
Shows whether job is unbilled, drafted, invoiced, or paid.

## Customers Page
Customer list with search.

Fields:

- Name
- Phone
- Email
- Contracted status
- Default rate
- Billing increment

Actions:

- View
- Edit
- Create new customer

## Customer Detail Page
Sections:

- Customer info
- Billing rules
- Open jobs
- Unbilled work
- Invoice history
- Payment history

## Invoices Page
Tabs:

- Drafts
- Sent/Open
- Paid
- Overdue

Invoice row/card:

- Invoice number
- Customer
- Date
- Total
- Balance
- Status

Actions:

- View
- Review
- Approve
- Record payment
- Export PDF

## Invoice Review Page
This is a critical screen.

It must clearly show:

- Customer
- Invoice date
- Terms
- Line items
- Time entries
- Parts
- Subtotal
- Tax if enabled
- Total
- Balance

Required buttons:

- `Approve Invoice`
- `Edit Invoice`
- `Back to Drafts`

No invoice should be sent/exported as final without review.

## Payments Page
Can be part of invoice detail or separate.

Fields:

- Invoice
- Payment date
- Amount
- Method
- Reference

## Voice Interaction Screen
When the user presses the voice button:

1. App shows listening state.
2. User speaks.
3. App transcribes.
4. App shows interpreted command.
5. App confirms result or asks one short follow-up question.

Example:

User says:

> New job for ABC Company. Wireless install. Start now.

App response:

> Starting wireless install for ABC Company now.

If missing info:

> I found two ABC customers. Which one?

## Mobile Design Rules
- No dense tables on small screens unless converted to stacked cards.
- Primary actions must be thumb-friendly.
- Use large buttons for Start, Stop, Save, Approve.
- Avoid hidden critical actions.
- Show money and billable time clearly.

## Empty States
Empty states should be useful, not placeholder text.

Examples:

No customers:

> No customers yet. Create your first customer or say “New customer.”

No jobs:

> No jobs yet. Start one by saying “New job for customer name.”

No invoices:

> No invoices yet. Completed unbilled jobs will appear here when ready.
