# Operational Capacity & Queue Model (Excel)

A two-tab **Excel / Google Sheets** operational capacity and queue forecasting model built to manage **45,000 insurance records across 25 clients** between **February 15 and April 1, 2027**, paired with SLA tracking and a contingency protocol for late-stage volume spikes.

## Why I Built This (The Problem)
High-volume support and operations teams frequently face uneven arrival spikes right before hard deadlines. Without a daily queue model, it is difficult to spot bottlenecks early, allocate headcount accurately, or prevent SLA misses when error bounces and revalidations pile up.

## How It Helps Support & Operations
* **Queue Management:** Tracks daily incoming volume, active backlogs, Mon–Sat working schedules, and Sunday edge cases across two structured tabs (`Inputs` and `Daily_Model`).
* **SLA & Turnaround Tracking:** Models revalidation turnarounds and e-card issuance timelines to flag risk before the April 1, 2027 cutoff—including heavy arrival waves (e.g., 27,000 lives arriving March 18–22 across Clients A, B, and C).
* **Scenario & Capacity Planning:** Tests three operational levers to clear backlogs on time:
  * Hiring up to 10 contract associates at ₹1,800 per working day through March 31.
  * Collecting early HR templates from up to 5 key clients to smooth incoming volume.
  * Applying bulk validation automation to raise daily associate capacity from 300 to 450 records per day.
* **Contingency Readiness (Plan B):** Pairs the spreadsheet with a fallback protocol for late March 21–22 error bounces that risk missing the April 1 e-card cutoff.

## What's Inside
* `Inputs` tab — Central assumptions for client volume, working days, associate capacity, and lever toggles.
* `Daily_Model` tab — Day-by-day queue, backlog, and SLA tracking schedule (2027-02-15 to 2027-04-01) with circular-reference-safe formulas.
* `screenshots/` — *(Optional)* Add a screenshot of your summary/dashboard view so reviewers can inspect the layout at a glance.

## How to Use It
1. Download the `.xlsx` file from this repository.
2. Open it in **Microsoft Excel** or upload it to **Google Sheets**.
3. Adjust the assumptions in the **`Inputs`** tab (headcount, automation toggle, or early client submissions) to see real-time queue and SLA impact in **`Daily_Model`**.

## Tools Used
* Microsoft Excel / Google Sheets (formula modeling, data validation, and operational capacity forecasting)

## Note on Data
This repository uses anonymized/mock client labels and sample operational assumptions for demonstration purposes and contains no real customer or company data.
