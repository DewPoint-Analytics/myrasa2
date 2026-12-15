<p align="center"><a href="https://dewpoint-analytics.github.io/myrasa2/dashboard/"><img src="images/banner.png" alt="MyRasa SmartMart: Smart Grocery Retail KPI Dashboard. Click to open the live dashboard." width="100%"></a></p>

<p align="center">
  <a href="https://dewpoint-analytics.github.io/myrasa2/dashboard/"><strong>Open the dashboard ↗</strong></a> ·
  <a href="https://dewpoint-analytics.github.io/myrasa2/report/"><strong>Read the report ↗</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-complete-16a34a?style=for-the-badge" alt="Status: complete">
  <img src="https://img.shields.io/badge/data-hypothetical-8b5cf6?style=for-the-badge" alt="Data: hypothetical">
  <img src="https://img.shields.io/badge/framework-TOE-0f766e?style=for-the-badge" alt="Framework: TOE">
  <img src="https://img.shields.io/badge/rows-1%2C008-2563eb?style=for-the-badge" alt="Rows: 1,008">
</p>

**What if a grocery chain could see its whole year at once?** MyRasa SmartMart turned 5 of its 21 outlets into SmartStores. This project follows a year of trading through Malaysia's festive peaks and school-holiday dips, and asks one question: **should the format scale, and how?**

The verdict: **fix, then scale.** The pilots win on experience but not yet on revenue, and the widest gap is people, not technology.

## 🎮 Try this on the dashboard

| | |
| --- | --- |
| ▶ **Play the year** | Watch every chart step through the 12 months |
| 🟢 **Pick November** | The festive peak, and longer queues with it |
| 🔴 **Pick June** | The school-holiday dip |
| 👨‍👩‍👧 **Segment: Young families** | 45% of sales and the biggest basket |
| 🧭 **TOE panel** | Technology, Organisation and Environment, each linked to a customer outcome |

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

## 🗺️ Roadmap

<p align="center"><img src="https://img.shields.io/badge/progress-10%20of%2010%20complete-16a34a?style=flat-square" alt="Progress: 10 of 10 complete"></p>

<p align="center">
  <img src="https://img.shields.io/badge/✓%2001-Repository-0f766e?style=for-the-badge&logo=github&logoColor=white" alt="Step 01: Repository, complete"> ➜
  <img src="https://img.shields.io/badge/✓%2002-Folders-0f766e?style=for-the-badge&logo=files&logoColor=white" alt="Step 02: Folders, complete"> ➜
  <img src="https://img.shields.io/badge/✓%2003-Data%20dictionary-0f766e?style=for-the-badge&logo=databricks&logoColor=white" alt="Step 03: Data dictionary, complete"> ➜
  <img src="https://img.shields.io/badge/✓%2004-1%2C008%20rows-0f766e?style=for-the-badge&logo=databricks&logoColor=white" alt="Step 04: 1,008 rows, complete"> ➜
  <a href="https://dewpoint-analytics.github.io/myrasa2/dashboard/"><img src="https://img.shields.io/badge/✓%2005-Dashboard-0f766e?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Step 05: Dashboard, complete"></a> ➜
  <img src="https://img.shields.io/badge/✓%2006-Filters%20%26%20segments-0f766e?style=for-the-badge" alt="Step 06: Filters & segments, complete"> ➜
  <img src="https://img.shields.io/badge/✓%2007-TOE%20%26%20journey-0f766e?style=for-the-badge" alt="Step 07: TOE & journey, complete"> ➜
  <img src="https://img.shields.io/badge/✓%2008-GitHub%20Pages-0f766e?style=for-the-badge&logo=githubpages&logoColor=white" alt="Step 08: GitHub Pages, complete"> ➜
  <img src="https://img.shields.io/badge/✓%2009-Notebook-0f766e?style=for-the-badge&logo=databricks&logoColor=white" alt="Step 09: Notebook, complete"> ➜
  <a href="https://dewpoint-analytics.github.io/myrasa2/report/"><img src="https://img.shields.io/badge/✓%2010-Report-16a34a?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Step 10: Report, complete"></a>
</p>

> [!NOTE]
> All data in this project is **hypothetical** and created for teaching. It does not describe any real company, store or customer.

<sub>Charts: Chart.js (MIT) · Trailer music: "Inspired" by Kevin MacLeod ([incompetech.com](https://incompetech.com)), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)</sub>

## ©️ Copyright

**© 2026 DewPoint Analytics. All rights reserved.** The dashboard, report, data, notebooks, code, images and trailer in this repository may not be copied, reproduced, modified, re-hosted or distributed, in whole or in part, without prior written permission from DewPoint Analytics. See [LICENSE](LICENSE).
