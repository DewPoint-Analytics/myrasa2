# 📖 Data Dictionary – MyRasa2

> [!NOTE]
> All data is **hypothetical** and created for teaching.

## Grain
**One row = one outlet × one month × one customer segment.**

21 outlets × 12 months × 4 segments = **1,008 rows** (calendar year 2026).

## Columns

### 🔑 Identifiers and filters
| Column | Type | Example | Meaning |
|---|---|---|---|
| `record_id` | text | R0001 | Unique row ID |
| `month` | date (YYYY-MM) | 2026-04 | Month of the record |
| `month_name` | text | April | Month name for the month picker |
| `scenario` | text | Festive | Festive, School holiday (start), School holiday (recovery) or Normal |
| `signal` | text | Green | Green = Festive, Red = holiday start, Amber = holiday recovery, Grey = Normal |
| `outlet_id` | text | OUT01 | Outlet code (OUT01–OUT21) |
| `outlet_name` | text | Cheras | Outlet location |
| `region` | text | Central | Central, Northern or Southern |
| `store_type` | text | SmartStore | SmartStore (5 pilots) or Standard (16) |
| `segment` | text | Young families | Young families, Working professionals, University students or Older shoppers |

### 🛒 Customer journey KPIs
| Stage | Column | Type | Unit | Meaning |
|---|---|---|---|---|
| 🔍 Pre-purchase | `app_sessions` | whole number | sessions | App visits before shopping |
| 🔍 Pre-purchase | `promo_redemption_pct` | decimal | % | Share of shoppers who used an app offer |
| 🏬 In-store | `footfall` | whole number | visitors | Shoppers entering the outlet |
| 🏬 In-store | `conversion_pct` | decimal | % | Share of visitors who bought something |
| 🏬 In-store | `avg_basket_rm` | decimal | RM | Average spend per transaction |
| 🏬 In-store | `self_checkout_pct` | decimal | % | Share of transactions through self-checkout or scan & go |
| 🏬 In-store | `avg_wait_min` | decimal | minutes | Average checkout wait |
| ⭐ Post-purchase | `repeat_rate_pct` | decimal | % | Shoppers who returned within 30 days |
| ⭐ Post-purchase | `nps` | whole number | –100 to 100 | Net Promoter Score |
| ⭐ Post-purchase | `complaints` | whole number | count | Complaints logged |

### 🧭 TOE drivers
| Dimension | Column | Type | Unit | Meaning |
|---|---|---|---|---|
| ⚙️ Technology | `system_uptime_pct` | decimal | % | Smart-system availability |
| 🏢 Organisation | `staff_trained_pct` | decimal | % | Staff trained on the new tech |
| 🌏 Environment | `competitor_pressure` | whole number | 0–100 index | Strength of nearby competitor promotions |

### 💰 Outcome
| Column | Type | Unit | Formula |
|---|---|---|---|
| `sales_rm` | decimal | RM | `footfall × conversion_pct / 100 × avg_basket_rm` |

---
© 2026 DewPoint Analytics. All rights reserved.
