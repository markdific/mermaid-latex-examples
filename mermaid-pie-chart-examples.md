# 10 Mermaid pie chart examples

From the [Mermaid pie chart guide](https://markdific.com/guides/mermaid-pie-chart-examples/). All data is fictional. You may copy, change and reuse the examples, including for commercial work, without attribution.

Open this file in a Markdown app that renders Mermaid to see the charts. For the Mermaid Live Editor or an .mmd file, copy only the lines inside a fence.

Tested on 6 December 2026 in Markdific 1.5.0 (Mermaid 11.15.0) and in Mermaid 10.9.6. Mermaid 10 sorts slices from largest to smallest; Mermaid 11 keeps the written order.

## 1. Budget Split Pie Chart

```mermaid
pie showData
    title Project budget 2027 (USD)
    "Engineering" : 120000
    "Marketing" : 60000
    "Design" : 45000
    "Hosting" : 18000
    "Contingency" : 12000
```

## 2. Survey Results Pie Chart

```mermaid
---
config:
  themeVariables:
    pie1: "#2e7d32"
    pie2: "#81c784"
    pie3: "#e0e0e0"
    pie4: "#ffb74d"
    pie5: "#e53935"
    pieOpacity: "1"
---
pie title Customer satisfaction survey (500 answers)
    "Very satisfied" : 212
    "Satisfied" : 168
    "Neutral" : 64
    "Dissatisfied" : 38
    "Very dissatisfied" : 18
```

## 3. Time Spent Pie Chart

```mermaid
pie showData
    title Where a developer week goes (hours)
    "Coding" : 18.5
    "Meetings" : 8
    "Code review" : 6.5
    "Email and chat" : 4.5
    "Planning" : 2.5
```

## 4. Website Traffic Sources Pie Chart

```mermaid
pie showData
    title Website traffic by source, November (%)
    "Organic search" : 46.2
    "Direct" : 21.4
    "Referral" : 12.9
    "Social" : 11.3
    "Email" : 8.2
```

## 5. Market Share Pie Chart

```mermaid
---
config:
  themeVariables:
    pie5: "#bdbdbd"
---
pie title Market share, project tools segment (fictional)
    "Company A" : 34
    "Company B" : 27
    "Company C" : 18
    "Company D" : 9
    "Others" : 12
```

## 6. Sales by Region Pie Chart

```mermaid
---
config:
  pie:
    textPosition: 0.6
---
pie showData
    title Sales by region, 2026 (USD million)
    "North America" : 4.2
    "Europe" : 3.1
    "Asia Pacific" : 2.4
    "Latin America" : 0.9
    "Middle East and Africa" : 0.6
```

## 7. Task Status Pie Chart

```mermaid
---
config:
  themeVariables:
    pie1: "#43a047"
    pie2: "#1e88e5"
    pie3: "#90a4ae"
    pie4: "#e53935"
    pieSectionTextColor: "#ffffff"
    pieOpacity: "1"
---
pie showData
    title Sprint 14 task status
    "Done" : 42
    "In progress" : 11
    "To do" : 23
    "Blocked" : 4
```

## 8. Browser Share Pie Chart

```mermaid
pie title Visitors by browser, example store (fictional)
    "Browser A" : 64.8
    "Browser B" : 18.6
    "Browser C" : 7.9
    "Browser D" : 5.1
    "Other" : 3.6
```

## 9. Energy Mix Pie Chart

```mermaid
---
config:
  themeVariables:
    pie1: "#fdd835"
    pie2: "#4fc3f7"
    pie3: "#ff8a65"
    pie4: "#4db6ac"
    pie5: "#9575cd"
    pie6: "#9e9e9e"
    pieOpacity: "1"
---
pie title Electricity mix of a fictional grid, 2026 (%)
    "Solar" : 28
    "Wind" : 24
    "Gas" : 22
    "Hydro" : 14
    "Nuclear" : 9
    "Coal" : 3
```

## 10. Tools Survey Pie Chart

```mermaid
---
config:
  themeVariables:
    pie1: "#0d47a1"
    pie2: "#1976d2"
    pie3: "#42a5f5"
    pie4: "#90caf9"
    pie5: "#cfd8dc"
    pieOpacity: "1"
    pieStrokeColor: "#ffffff"
    pieStrokeWidth: "3px"
    pieOuterStrokeWidth: "0px"
    pieSectionTextColor: "#ffffff"
    pieTitleTextSize: "22px"
    pieLegendTextSize: "15px"
---
pie title Where the team writes documentation (32 answers)
    "Markdown files in Git" : 14
    "Wiki" : 8
    "Shared documents" : 6
    "Slides" : 2
    "Other" : 2
```

## Bar chart alternative for many categories

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1976d2"
---
xychart-beta horizontal
    title "Support tickets by product area"
    x-axis ["Login", "Billing", "Export", "Sync", "Search", "Settings", "Notifications", "Mobile app", "Integrations", "Other"]
    y-axis "Tickets" 0 --> 200
    bar [182, 141, 96, 88, 61, 47, 39, 33, 28, 21]
```
