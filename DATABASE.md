# VoiceTime — Database Design

## Target Database
- MySQL 5.7 compatible.
- Use InnoDB.
- Use utf8mb4.
- Use foreign keys where practical.

## Tables

### customers
Stores client/customer records.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- name VARCHAR(255) NOT NULL
- address TEXT NULL
- phone VARCHAR(50) NULL
- email VARCHAR(255) NULL
- default_rate DECIMAL(10,2) NULL
- billing_increment_minutes INT NOT NULL DEFAULT 60
- minimum_billable_minutes INT NULL
- contracted TINYINT(1) NOT NULL DEFAULT 0
- notes TEXT NULL
- active TINYINT(1) NOT NULL DEFAULT 1
- created_at DATETIME NOT NULL
- updated_at DATETIME NOT NULL

### jobs
Stores work/jobs tied to customers.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- customer_id INT NOT NULL
- name VARCHAR(255) NOT NULL
- address TEXT NULL
- status ENUM('active','completed','billed','archived') NOT NULL DEFAULT 'active'
- created_at DATETIME NOT NULL
- started_at DATETIME NULL
- completed_at DATETIME NULL
- updated_at DATETIME NOT NULL

### time_entries
Stores actual and billable time.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- customer_id INT NOT NULL
- job_id INT NOT NULL
- start_time DATETIME NOT NULL
- end_time DATETIME NULL
- actual_minutes INT NULL
- billable_minutes INT NULL
- hourly_rate DECIMAL(10,2) NULL
- description TEXT NULL
- status ENUM('open','unbilled','invoiced','paid') NOT NULL DEFAULT 'open'
- invoice_id INT NULL
- created_at DATETIME NOT NULL
- updated_at DATETIME NOT NULL

### parts
Stores billable parts/materials.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- customer_id INT NOT NULL
- job_id INT NULL
- invoice_id INT NULL
- part_name VARCHAR(255) NOT NULL
- part_number VARCHAR(255) NULL
- vendor VARCHAR(255) NULL
- quantity DECIMAL(10,2) NOT NULL DEFAULT 1
- unit_cost DECIMAL(10,2) NULL
- markup_percent DECIMAL(5,2) NOT NULL DEFAULT 25.00
- billable_unit_price DECIMAL(10,2) NULL
- total_billable DECIMAL(10,2) NULL
- price_source VARCHAR(255) NULL
- price_confirmed_by_user TINYINT(1) NOT NULL DEFAULT 0
- status ENUM('unbilled','invoiced','paid') NOT NULL DEFAULT 'unbilled'
- created_at DATETIME NOT NULL
- updated_at DATETIME NOT NULL

### invoices
Stores invoice header records.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- customer_id INT NOT NULL
- invoice_number VARCHAR(50) NULL
- invoice_date DATE NOT NULL
- due_date DATE NULL
- status ENUM('draft','approved','sent','partial','paid','void') NOT NULL DEFAULT 'draft'
- subtotal DECIMAL(10,2) NOT NULL DEFAULT 0.00
- tax DECIMAL(10,2) NOT NULL DEFAULT 0.00
- total DECIMAL(10,2) NOT NULL DEFAULT 0.00
- balance DECIMAL(10,2) NOT NULL DEFAULT 0.00
- notes TEXT NULL
- created_at DATETIME NOT NULL
- updated_at DATETIME NOT NULL

### invoice_lines
Stores line items for invoices.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- invoice_id INT NOT NULL
- source_type ENUM('time','part','manual') NOT NULL
- source_id INT NULL
- description TEXT NOT NULL
- quantity DECIMAL(10,2) NOT NULL DEFAULT 1
- rate DECIMAL(10,2) NOT NULL DEFAULT 0.00
- amount DECIMAL(10,2) NOT NULL DEFAULT 0.00
- created_at DATETIME NOT NULL

### payments
Stores payments against invoices.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- invoice_id INT NOT NULL
- payment_date DATE NOT NULL
- amount DECIMAL(10,2) NOT NULL
- method VARCHAR(100) NULL
- reference VARCHAR(255) NULL
- notes TEXT NULL
- created_at DATETIME NOT NULL

### assistant_events
Stores assistant prompts, commands, and follow-up items.

Fields:

- id INT AUTO_INCREMENT PRIMARY KEY
- event_type VARCHAR(100) NOT NULL
- status ENUM('open','resolved','dismissed') NOT NULL DEFAULT 'open'
- message TEXT NOT NULL
- related_type VARCHAR(100) NULL
- related_id INT NULL
- created_at DATETIME NOT NULL
- resolved_at DATETIME NULL

## Calculation Rules

### Actual Minutes
If start_time and end_time exist:

actual_minutes = difference in minutes between start_time and end_time

### Billable Minutes
Apply customer billing rule:

- If customer.billing_increment_minutes = 30, round up to next 30 minutes.
- If customer.billing_increment_minutes = 60, round up to next 60 minutes.
- If minimum_billable_minutes exists, billable_minutes must not be below it.

### Time Line Amount
amount = (billable_minutes / 60) * hourly_rate

### Part Billable Price
billable_unit_price = unit_cost * 1.25

total_billable = quantity * billable_unit_price

### Invoice Balance
balance = invoice.total - SUM(payments.amount)

Invoice status should update based on balance:

- balance = total: sent/unpaid
- balance > 0 and balance < total: partial
- balance <= 0: paid
