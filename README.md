<div align="center">

<img src="images/banner.png" alt="MyRasa SmartMart – Smart Grocery Retail KPI Dashboard" width="100%" />

**An interactive, playable KPI dashboard for the MyRasa SmartMart smart-retail case**

![Status](https://img.shields.io/badge/status-complete-16a34a?style=for-the-badge)
![Data](https://img.shields.io/badge/data-hypothetical-8b5cf6?style=for-the-badge)
![Framework](https://img.shields.io/badge/framework-TOE-0f766e?style=for-the-badge)
![Rows](https://img.shields.io/badge/rows-~1%2C000-2563eb?style=for-the-badge)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/DewPoint-Analytics/myrasa2?style=flat-square)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey?style=flat-square)

[**🚀 Live dashboard**](https://dewpoint-analytics.github.io/myrasa2/dashboard/) · [**📄 Case report**](https://dewpoint-analytics.github.io/myrasa2/report/) · [📊 Data](data/) · [📓 Notebooks](notebooks/)

</div>

---

## 📑 Contents
- [About the case](#-about-the-case)
- [What the dashboard does](#-what-the-dashboard-does)
- [Seasonal scenarios](#-seasonal-scenarios)
- [TOE framework](#-toe-framework)
- [Customer journey](#-customer-journey)
- [Repository structure](#️-repository-structure)
- [Roadmap](#️-roadmap)
- [Data notice](#️-data-notice)

## 🏪 About the case
MyRasa SmartMart runs **21 outlets**, and **5** of them are pilot **SmartStores**. This project asks what drives the adoption and performance of smart-retail technology, and where in the customer journey it pays off.

## 🎮 What the dashboard does
| Feature | What you can do |
|---|---|
| 📅 Month picker | Choose a month and see its seasonal scenario |
| 🎛️ Filters | Narrow by outlet and store type (pilot or standard) |
| 👥 Segments | Compare customer segments side by side |
| 🧭 TOE panel | See KPIs grouped by Technology, Organisation and Environment |
| 🛒 Journey view | Follow KPIs from pre-purchase to post-purchase |

## 🚦 Seasonal scenarios
| Signal | Scenario | What it means |
|---|---|---|
| 🟢 Green | Festive months | Demand peaks and KPIs are strong |
| 🔴 Red | School holidays (start) | Footfall drops and KPIs come under pressure |
| 🟠 Amber | School holidays (recovery) | KPIs recover toward normal |

## 🧭 TOE framework
| Dimension | Key question | Example KPIs |
|---|---|---|
| ⚙️ Technology | Is the smart tech working and being used? | Self-checkout uptime, app usage |
| 🏢 Organisation | Is the business ready for it? | Staff trained, process compliance |
| 🌏 Environment | What is happening outside the store? | Competitor pressure, seasonal demand |

## 🛒 Customer journey
```mermaid
flowchart LR
    A["🔍 <b>Pre‑purchase</b><br/>App, promotions, search"] ==> B["🏬 <b>In-store</b><br/>Smart shelves, self-checkout"]
    B ==> C["⭐ <b>Post‑purchase</b><br/>Loyalty, feedback, returns"]
    classDef pre fill:#dbeafe,stroke:#3b82f6,stroke-width:2px,color:#1e3a8a
    classDef store fill:#dcfce7,stroke:#22c55e,stroke-width:2px,color:#14532d
    classDef post fill:#ffedd5,stroke:#f97316,stroke-width:2px,color:#7c2d12
    class A pre
    class B store
    class C post
```

## 🗂️ Repository structure
```
myrasa2/
├── data/        dataset (~1,000 rows) and data dictionary
├── dashboard/   interactive dashboard (HTML, CSS, JS)
├── notebooks/   Databricks analysis notebook
└── report/      Harvard-style case report
```

## 🖼️ Preview

**Interactive dashboard:** play the year, pick a month, and filter by region, store type and segment.

<a href="https://dewpoint-analytics.github.io/myrasa2/dashboard/"><img src="images/dashboard-preview.jpg" alt="MyRasa2 dashboard preview" width="100%" /></a>

**Case report:** the Harvard-style write-up with the "Fix, then scale" recommendation.

<a href="https://dewpoint-analytics.github.io/myrasa2/report/"><img src="images/report-preview.jpg" alt="MyRasa2 case report preview" width="100%" /></a>

### 📱 Scan to open

<table>
  <tr>
    <td align="center"><img src="images/qr-dashboard.png" alt="QR code for the dashboard" width="180" /><br /><b>Dashboard</b></td>
    <td align="center"><img src="images/qr-report.png" alt="QR code for the case report" width="180" /><br /><b>Case report</b></td>
  </tr>
</table>

## 🗺️ Roadmap
- [x] Create the repository
- [x] Set up folders
- [x] Design the data dictionary
- [x] Generate ~1,000 rows of hypothetical data
- [x] Build the dashboard
- [x] Add month picker, filters and segments
- [x] Add the TOE panel and journey view
- [x] Publish with GitHub Pages
- [x] Build the Databricks notebook
- [x] Write the Harvard-style report

## ⚠️ Data notice
> [!NOTE]
> All data in this project is **hypothetical** and created for teaching. It does not describe any real company, store or customer.

---

<div align="center">

© 2026 DewPoint Analytics. All rights reserved.

</div>
