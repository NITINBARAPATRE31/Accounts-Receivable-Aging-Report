📋 Accounts Receivable Aging Report — Excel Project
A dynamic AR Aging Report built in Microsoft Excel using date-based formulas to classify 138 outstanding invoices into standard aging buckets — auto-updating daily based on a single reference date cell.

🖼️ Dashboard Preview

This workbook replicates a real-world credit control and collections tool used in finance teams across corporate, BPO, and accounting environments. The core architecture uses dynamic date formulas so the aging buckets recalibrate automatically — no manual updates required.
Invoice Range: ABC/123 to ABC/260
Total Invoices: 138
Reporting Type: Dynamic (reference-date driven).

Use Case: Collections prioritization, bad debt provisioning, credit control.

💡 Key Financial Highlights
Metric
Value
Total Outstanding Receivables
~₹29,26,000 (~₹29.26 Lakhs)
Invoices in >120 Days Bucket
138 of 138 (100%)
Invoices in 0–30 / 31–60 / 61–90 / 91–120
0 (all overdue >120 days)
Lowest Invoice Amount
~₹193
Highest Invoice Amount
~₹1,13,000
High-Value Overdue Invoices
₹77K, ₹61K, ₹62K (unpaid)
⚠️ Critical finding: 100% of the receivables pool is overdue beyond 120 days — indicating a severe collections backlog requiring immediate escalation and provisioning review.

📂 Workbook Structure
Sheet
Description
AR Aging Report
Single-sheet aging tracker with formula-driven buckets
Column Layout
Column
Description
Invoice Number
Unique ID (ABC/123 → ABC/260)
Invoice Date
Date invoice was raised
Invoice Amount (₹)
Outstanding amount per invoice
0–30 Days
Amount bucket: current (within 30 days)
31–60 Days
Amount bucket: 1 month overdue
61–90 Days
Amount bucket: 2 months overdue
91–120 Days
Amount bucket: 3 months overdue
>120 Days
Amount bucket: severely overdue

⚙️ Formula Architecture
The core logic uses a dynamic reference date cell (e.g., TODAY() or a fixed input cell) to calculate the age of each invoice at runtime.
Aging bucket logic (pseudocode):
Code
Days Outstanding = Reference Date − Invoice Date
If Days Outstanding      ≤ 30  → populate 0–30 bucket
Else if Days Outstanding ≤ 60  → populate 31–60 bucket
Else if Days Outstanding ≤ 90  → populate 61–90 bucket
Else if Days Outstanding ≤ 120 → populate 91–120 bucket
Else                           → populate >120 bucket

Implemented in Excel using:
TODAY() — live reference date
IF / nested IF conditions
Date arithmetic (Reference Date - Invoice Date)
Conditional value assignment per bucket column
Changing the reference date cell instantly recalculates all 138 invoice buckets — making this a zero-maintenance live report.

📊 Key Insights
Collections Status
The entire receivables pool (₹29.26L) sits in the >120 days bracket
No invoices are current or recently overdue — this indicates a stale, backlogged AR portfolio
Immediate collections outreach and escalation protocol recommended for high-value invoices (₹77K, ₹61K, ₹62K)
Bad Debt Provisioning Signal
With 100% of invoices >120 days overdue, standard provisioning policy would flag this entire pool for doubtful debt review
Finance teams would typically apply 50–100% provision on >120 day buckets depending on policy
Credit Control Use
Report can be sorted by bucket and amount to prioritize high-value overdue collections first
Reference date can be backdated to simulate historical aging snapshots.

🛠️ Tools & Techniques Used
Microsoft Excel — Report design and formula logic
Date Arithmetic — Dynamic age calculation per invoice
Nested IF Formulas — Conditional bucket assignment
TODAY() Function — Live auto-updating reference date
SUM / SUMIF — Bucket totals and outstanding balance
Conditional Formatting — Visual severity indicators by aging tier.

🎯 Skills Demonstrated
Accounts Receivable (AR) process understanding
Aging bucket methodology (standard 30/60/90/120 day framework)
Dynamic formula design — zero manual recalculation required
Credit control and collections prioritization logic
Bad debt provisioning awareness
Real-world finance operations applicability.

📁 Files in This Repository
File
Description
Aging-Formula-in-Excel.xlsx
Main Excel workbook
README.md
Project documentation
aging_report_preview.png
