# Test Management Dashboard

A test-execution tracking dashboard that works with **any test tool**: one engine, one
config file per tool, no new code for each client.

> **Note:** Built at Bristlecone for client US Agribussiness. The code and test data belong to the
> company and the client, so this repository describes the project only.

---

## 📌 Overview

Every client uses a different test tool (ServiceNow SPM, JIRA, HP ALM and others), but
about 80% of the data is the same: scenarios, steps, defects, status, tester and dates.
The other 20% (names of columns, status values, scope rules) goes into a **config file**.

The dashboard reads an Excel export from the tool, converts it into one common model and
shows the same management views for every tool.

## 🧩 Views

| View | What it shows |
|---|---|
| **Overview** | Earned vs Burned %, completion, blocked steps and open defects, by release and function |
| **Scenarios** | Filter by function, release and status, with search and sorting |
| **Steps** | Every test step with status, assignee and defects |
| **Testers** | Workload, completion, next steps, blocked steps and open defects per tester |
| **Blockers & Next Steps** | What is blocked, and what is ready to test next |
| **Plan builder** | Finds each scenario's next testable step automatically |
| **Trend** | Progress over time from saved snapshots |
| **Open Defects** | Searchable defect list |

## 📏 Key Metrics (set in the config)

| Metric | Rule |
|---|---|
| Earned % | Sum of step % complete ÷ in-scope steps |
| Burned % | Business days passed ÷ total business days |
| Scenario complete | Every step is closed complete (skipped counts as incomplete) |
| Step blocked | Incomplete, status Red, and a defect reported against it |

## ✨ Frontend Features (Vanilla JavaScript)

- Function scope chips: pick functions and all metrics recalculate in the browser
- Sortable tables, filters and search on every view
- KPI cards that open the related list when clicked
- Trend chart drawn in SVG, without a chart library
- Table columns can be resized by dragging
- Each user's filter choice is remembered in the browser (localStorage)

## 🔌 Adding a New Test Tool

1. Copy the ServiceNow config file
2. Change the sheet names, column mappings and status values
3. Point the app to the new config: same dashboard, new tool

## 🛠️ Tech Stack

Python · Flask · OpenPyXL · Vanilla JavaScript · HTML/CSS · SVG


