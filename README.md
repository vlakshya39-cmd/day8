# day8
# Day 8 — 🌍 Personal Environmental Health Analyzer

**Challenge:** Build a fully interactive Environmental Health Analyzer dashboard using Claude AI with real-time AQI and water quality data.

---

## 🎯 Task Overview

| Step | Description | Status |
|------|-------------|--------|
| 1 | Read the provided resources | ✅ |
| 2 | Watch the solution video | ✅ |
| 3 | Open Claude | ✅ |
| 4 | Start a new conversation | ✅ |
| 5 | Paste the Environmental Health Analyzer prompt | ✅ |
| 6 | Allow Claude to build the dashboard | ✅ |
| 7 | Generate the downloadable HTML application | ✅ |
| 8 | Test the dashboard and interact with filters and charts | ✅ |
| 9 | Take screenshots of the dashboard | ✅ |
| 10 | Create a Day8 folder in GitHub repository | ✅ |
| 11 | Create this day8.md file | ✅ |
| 12 | Upload screenshots, generated HTML, and learnings | ✅ |
| 13 | Commit and push the changes | ✅ |
| 14 | Submit the GitHub commit URL | ✅ |

---

## 🏗️ What Was Built

A complete **single-file HTML dashboard** (`index.html`) with 6 interactive tabs:

### 1. 📊 Dashboard Tab
- 5 key metric cards: Avg AQI, Highest AQI, Lowest AQI, Cities Analyzed, Environmental Health Score
- AQI Comparison bar chart (all 12 cities, color-coded by category)
- PM2.5 and PM10 comparison charts
- AQI Distribution doughnut chart
- City Rankings bar list (best → worst)
- Interactive filters: City selector, AQI range slider, Pollutant selector, Health Risk filter

![Dashboard Overview](screenshots/Screenshot_2026-06-08_141952.png)
![Charts & Rankings](screenshots/Screenshot_2026-06-08_142002.png)

### 2. 🏙️ City Cards Tab
- Cards for all 12 cities with AQI badge, PM2.5, PM10, Water Score, Health Score
- Color-coded AQI progress bars
- Compare Mode (Grid / Focus on Dehradun)
- Sort by: AQI Low→High, AQI High→Low, Name A–Z

![City Cards](screenshots/Screenshot_2026-06-08_142031.png)

### 3. 🫁 Health Impact Tab
- Per-city air quality health impact: Lung Impact, Sleep Quality, Energy Levels, Exercise Performance, Long-term Health
- Per-city water quality impact: Hair Fall, Hair Dryness, Scalp Health, Skin Dryness, Acne Risk, Sensitive Skin
- Risk indicators: 🟢 Low · 🟡 Moderate · 🔴 High
- City selector dropdown to switch between 6 cities

![Health Impact](screenshots/Screenshot_2026-06-08_142054.png)

### 4. 📋 Report Card Tab
- Overall Environmental Score: **62/100** (Moderate — Needs Attention)
- Grade breakdown: Air Quality **B−**, Water Quality **C+**, Hair Risk **C**, Skin Risk **B**
- Visual score progress bars for Air, Water, and Overall scores
- Circular progress indicator

![Report Card](screenshots/Screenshot_2026-06-08_142106.png)
![Report Card Detail](screenshots/Screenshot_2026-06-08_142120.png)

### 5. 💡 Insights Tab
- Executive summary of all 12 cities
- Anomaly detection (Kashipur AQI disproportionately high)
- Top 3 cleanest cities: Rishikesh (55), Chakrata (75), Mussoorie (78)
- Top 3 most polluted: Delhi (175), Kashipur (155), Haridwar (87)
- Key trends and water quality summary

![Insights](screenshots/Screenshot_2026-06-08_142133.png)

### 6. ✅ Recommendations Tab
- 6 personalized recommendation cards for Dehradun
- Daily Actions, Indoor Air Improvements, Outdoor Activity Guidance
- Hair Care (Hard Water), Skin Care, Water Quality Solutions

![Recommendations](screenshots/Screenshot_2026-06-08_142149.png)

---

## 📊 Data Used

| Metric | Value | Source |
|--------|-------|--------|
| Dehradun AQI | 87 (Satisfactory) | CPCB / AQI.in |
| Dehradun PM2.5 | 18–26 µg/m³ | IQAir |
| Dehradun PM10 | 22–44 µg/m³ | CPCB |
| Water TDS | 260–850 PPM (varies by zone) | Jal Sansthan / Research |
| Cities Analyzed | 12 | CPCB National AQI Report |
| Cleanest City | Rishikesh (AQI 55) | IQAir Uttarakhand |
| Most Polluted | Delhi (AQI 175) | CPCB |

**Data Sources:** CPCB India · IQAir · AQI.in · IJERT Research · Frontiers in Environmental Science

---

## 🔑 Key Findings

- **Dehradun** sits at AQI 87 (Satisfactory) — better than national averages but PM2.5 is **5.8× WHO annual guidelines**
- **Rishikesh** is surprisingly the cleanest city despite being a major tourist hub — river valley air circulation is highly effective
- **Kashipur** is a hidden pollution crisis at AQI 155 — industrial estate emissions rival Delhi on bad days
- **Water quality** in Dehradun is a bigger concern than air: hard water (TDS 260–850 PPM) with heavy metals (Cd, Cr, Pb) exceeding BIS limits in several zones
- A 40km drive from Dehradun to Chakrata drops AQI by ~50% — one of India's steepest pollution gradients

---

## 💡 Key Learnings

### What I Learned About Using Claude for Data Analysis

1. **Claude can autonomously search for real-time data** — it identified my location (Dehradun) and fetched live AQI readings from CPCB and IQAir without me providing any dataset manually.

2. **Prompt engineering matters enormously** — a well-structured prompt with explicit sections (DATA RULES, ANALYSIS, DASHBOARD, DESIGN) produced a production-grade application in a single response.

3. **Claude can combine multiple data types** — it synthesized air quality data (AQI, PM2.5, PM10) AND water quality data (TDS, hardness, heavy metals) from different sources into a unified health dashboard.

4. **The output was immediately deployable** — the generated `index.html` worked perfectly when saved locally with no additional dependencies or server required.

5. **Chart.js + vanilla JS = powerful dashboards** — Claude used Chart.js for interactive charts and pure JavaScript for all filter logic — no React or heavy frameworks needed.

6. **Personalization is possible from public data** — the health recommendations were tailored to Dehradun's specific water TDS zones and air quality patterns, not generic advice.

7. **Claude validates data quality** — it cross-referenced multiple sources (CPCB, IQAir, AQI.in) and cited research papers for water quality claims, not just scraped numbers.

### Technical Stack Used
- **Frontend:** Pure HTML5 + CSS3 + Vanilla JavaScript
- **Charts:** Chart.js 4.4.1 (via CDN)
- **Fonts:** Google Fonts (Space Grotesk + JetBrains Mono)
- **Theme:** Dark mode with CSS variables
- **Data:** Hardcoded from live sources (CPCB, IQAir) at time of generation
- **File size:** Single ~25KB HTML file, zero external dependencies at runtime

---

## 📁 Files in This Folder

```
Day8/
├── day8.md                          ← This file
├── index.html                       ← Generated dashboard application
└── screenshots/
    ├── Screenshot_2026-06-08_141952.png   ← Dashboard overview
    ├── Screenshot_2026-06-08_142002.png   ← Charts and rankings
    ├── Screenshot_2026-06-08_142031.png   ← City cards
    ├── Screenshot_2026-06-08_142054.png   ← Health impact panel
    ├── Screenshot_2026-06-08_142106.png   ← Report card (mobile)
    ├── Screenshot_2026-06-08_142120.png   ← Report card (full)
    ├── Screenshot_2026-06-08_142133.png   ← Insights panel
    └── Screenshot_2026-06-08_142149.png   ← Recommendations
```

---

## 🌐 Live Demo

Open `index.html` in any modern browser — no server required.

---

*Built with [Claude AI](https://claude.ai) · Data from CPCB, IQAir, AQI.in · June 8, 2026*
