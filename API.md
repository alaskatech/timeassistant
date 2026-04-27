# VoiceTime — API and Action Specification

## Purpose
This document defines the app actions the AI assistant and UI can call.

The AI must not directly write arbitrary SQL. It must call controlled backend actions.

## Core Actions

### create_customer
Creates a customer.

Input:

```json
{
  "name": "ABC Company",
  "address": null,
  "phone": null,
  "email": null,
  "default_rate": 125.00,
  "billing_increment_minutes": 60,
  "contracted": false
}
```

Output:

```json
{
  "success": true,
  "customer_id": 123
}
```

### start_job
Starts a job timer.

Input:

```json
{
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "address": null,
  "start_time": "now"
}
```

Behavior:

- Find or create customer if allowed.
- Create job if no matching open job exists.
- Create open time entry with start_time.
- Return active job summary.

### stop_job
Stops an active job timer.

Input:

```json
{
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "end_time": "now"
}
```

Behavior:

- Find matching active job/time entry.
- Stop timer.
- Calculate actual minutes.
- Calculate billable minutes.
- Ask for confirmation if match is ambiguous.

### add_manual_time
Adds time without timer.

Input:

```json
{
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "hours": 4,
  "description": "Installed server and wireless network"
}
```

### add_part
Adds a part/material to a job.

Input:

```json
{
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "part_name": "Ubiquiti U6 Pro",
  "part_number": "U6-PRO",
  "quantity": 1,
  "unit_cost": null
}
```

Behavior:

- Search known parts history first.
- If unit_cost is known, apply 25% markup.
- If unit_cost is unknown, ask the user for cost.
- Never guess the cost.

### create_invoice_drafts
Creates invoice drafts from unbilled work.

Input:

```json
{
  "customer_id": null,
  "through_date": "today"
}
```

Behavior:

- Group unbilled time and parts by customer.
- Create draft invoices only.
- Do not send.

### approve_invoice
Approves a draft invoice.

Input:

```json
{
  "invoice_id": 1001
}
```

Behavior:

- Confirm user approval.
- Mark invoice approved.
- Do not send unless a separate send/export action exists and is confirmed.

### record_payment
Records payment against invoice.

Input:

```json
{
  "invoice_id": 1001,
  "amount": 500.00,
  "payment_date": "today",
  "method": "check",
  "reference": "1234"
}
```

Behavior:

- Create payment.
- Recalculate invoice balance.
- Update invoice status.

## Assistant Command Examples

### Start Job
User:

> Jarvis, new job for ABC Company, wireless install, start now.

Assistant action:

```json
{
  "action": "start_job",
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "start_time": "now"
}
```

Assistant response:

> Started wireless install for ABC Company.

### Stop Job
User:

> ABC wireless job completed.

Assistant action:

```json
{
  "action": "stop_job",
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "end_time": "now"
}
```

Assistant response:

> Stopped ABC Company wireless install. Actual time was 2 hours 12 minutes. Billable time is 2.5 hours. Save it?

### Add Part With Known Cost
User:

> Add one Ubiquiti U6 Pro to the ABC wireless job. Cost was 159 dollars.

Assistant action:

```json
{
  "action": "add_part",
  "customer_name": "ABC Company",
  "job_name": "Wireless install",
  "part_name": "Ubiquiti U6 Pro",
  "quantity": 1,
  "unit_cost": 159.00
}
```

Assistant response:

> Added Ubiquiti U6 Pro. Cost $159.00, billable price $198.75.

### Add Part With Unknown Cost
User:

> Add a Ubiquiti U6 Pro to the ABC wireless job.

Assistant response if no known price:

> I do not have a current cost for that part. What did you pay for it?
