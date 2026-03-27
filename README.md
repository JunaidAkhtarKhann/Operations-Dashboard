Ops Command: Advanced Operational Intelligence Dashboard

A high-performance, Power BI-inspired interactive dashboard built using Google Apps Script, Google Charts API, and Bootstrap 5. This suite transforms raw spreadsheet data into a three-layered intelligence tool for Executive, Regional, and Incident analysis.

🚀 Key Features

1. Executive Dashboard (The Nerve Center)

9 Core KPI Matrix: Real-time tracking of Total Revenue, Trips, Completion Rates, Cancellation %, On-Time Performance, and more.

Trend Analysis: Multi-axis line charts comparing Revenue vs. Trip volume.

Market Distribution: Business segment and Duty type (Local/Airport/Outstation) breakdowns.

Client Insights: Top 5 Client revenue contribution via interactive doughnut charts.

2. Regional Head (RH) Review

Performance Benchmarking: Side-by-side comparison of Regional Heads across revenue and trip volume.

Efficiency Metrics: Fleet utilization and on-time performance tracking by region.

Strategic Contribution: Revenue concentration analysis.

3. Incident & Risk Analysis

Safety Tracking: Granular breakdown of Minor Accidents, Vehicle Breakdowns, and Traffic Challans.

Cost Control: Comparative analysis of Incident Costs vs. Challan Costs.

Customer Satisfaction: Complaint volume and percentage tracking.

🛠️ Tech Stack

Backend: Google Apps Script (JavaScript/V8)

Frontend: HTML5, CSS3 (Custom Grid System), JavaScript (ES6+)

Visualizations: Google Charts API

UI Framework: Bootstrap 5 & Bootstrap Icons

Database: Google Sheets (as a headless CMS/Database)

📊 Business Logic & Data Normalization

The system features a robust server-side logic layer that:

Normalizes disparate data types (percentages, currencies, and dates) from Google Sheets.

Implements cascading filters (Month, Location, Business) that update the UI dynamically without page reloads.

Calculates complex derived metrics like "Avg Revenue per Trip" and "Incident per 100 Trips" on the fly.

🔧 Installation & Setup

Create a new Google Sheet and populate it with your operational data.

Open Extensions > Apps Script.

Create four files: Code.gs, Index.html, JavaScript.html, and css.html.

Copy the source code from this repository into the respective files.

Click Deploy > New Deployment and select Web App.

Set "Execute as" to Me and "Who has access" to Anyone.

🛡️ License

Distributed under the MIT License. See LICENSE for more information.

Developed by [Your Name] Transforming raw data into actionable operational intelligence.
