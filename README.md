# HSE-performance-Dashboard-Power-BI
Health, Safety &amp; Environment (HSE) Performance Dashboard is a Power BI solution designed to monitor, analyze, and visualize key safety metrics across projects and departments. It provides management and stakeholders with real‑time insights into workplace safety performance, compliance, and risk trends.


HSE-Performance-Dashboard/
├── dashboard.pbix
├── data/
│   └── sample_data.csv
├── images/
│   └── dashboard_preview.png
├── README.md
└── LICENSE

🔹 Key Features
Incident Tracking – Lost Time Injuries (LTI), Near Misses, First Aid Cases, and Recordable Incidents.

KPI Monitoring – LTIFR (Lost Time Injury Frequency Rate), TRIR (Total Recordable Incident Rate), and Safety Observation Counts.

Trend Analysis – Monthly and yearly comparisons of incidents and safety performance.

Training & Compliance – Hours of safety training completed, audit scores, and compliance status.

Interactive Visuals – Drill‑through pages for department‑level analysis, filters by site/project, and dynamic charts.

🔹 Benefits
Provides real‑time visibility into safety performance.

Helps identify high‑risk areas and recurring issues.

Supports data‑driven decision making for safety improvements.

Enhances transparency and reporting for management and HSE teams.

🔹Key DAX Measures used in Dashboards

1. Total Man-HoursDAXTotal Man-Hours = SUM(Fact_ManHours[Monthly_ManHours])Total WorkforceDAXTotal Workforce =
AVERAGEX(
    VALUES(Fact_ManHours[MonthYear]),
    CALCULATE(SUM(Fact_ManHours[Workforce]))
)

2. Recordable Incidents - OSHA TRIR la LTI + Medical Treatment + Restricted WorkDAXRecordable Incidents =
CALCULATE(
    COUNTROWS(Fact_Incidents),
    Fact_Incidents[IncidentType] IN {"LTI", "Medical Treatment", "Restricted Work"}
)

3. TRIR - Total Recordable Incident Rate per 200,000 hoursDAXTRIR =
DIVIDE(
    [Recordable Incidents] * 200000,
    [Total Man-Hours],
    0
)

4. LTI CountDAXLTI Count =
CALCULATE(
    COUNTROWS(Fact_Incidents),
    Fact_Incidents[IncidentType] = "LTI"
)

5. LTIFR - Lost Time Injury Frequency Rate per 1M hoursDAXLTIFR =
DIVIDE(
    [LTI Count] * 1000000,
    [Total Man-Hours],
    0
)

6. Near Miss CountDAXNear Miss =
CALCULATE(
    COUNTROWS(Fact_Incidents),
    Fact_Incidents[IncidentType] = "Near Miss"
)

7. First Aid CountDAXFirst Aid =
CALCULATE(
    COUNTROWS(Fact_Incidents),
    Fact_Incidents[IncidentType] = "First Aid"
)

8. Safety Walk-throughsDAXSafety Walk-throughs =
CALCULATE(
    COUNTROWS(Fact_Incidents),
    Fact_Incidents[IncidentType] = "Safety Walk-through"
)
9. Safe Man-Hours MilestoneDAXSafe Man-Hours Text =
"2M+ Safe Man-Hours: " & FORMAT([Total Man-Hours]/1000000, "0.00") & "M"
