# 🛒 Pakistan Grocery Store Analysis 2023
### From Store Owner to Data Analyst — A Real-World Analysis

![Business Calendar](Q10_business_calendar.png)

---

## 🌟 What Makes This Project Unique

This is not a Kaggle dataset.
This is not a practice exercise.

This dataset was built from **15 years of real memory** 
as a grocery store owner in Pakistan. Every price, 
every seasonal pattern, every festival spike, every 
waste problem — all real. All lived.

I didn't just analyze data. I analyzed my own life.

---

## 📌 Business Problem

A small grocery store in Pakistan operates in a highly 
seasonal environment driven by summer heat, Islamic 
festivals, and perishable produce waste.

**The core questions:**
- Where is the money actually coming from?
- Which festivals drive the highest revenue?
- How much is being silently lost to waste?
- What does the data recommend for each month?

---

## 📊 Dataset Overview

| Detail | Value |
|--------|-------|
| Time Period | January 1 – December 31, 2023 |
| Total Records | 365 rows (one per day) |
| Categories | Fruits, Vegetables, Fresh Juices, Milkshakes |
| Products | 22 individual products |
| Islamic Periods | Ramadan, Eid ul Fitr, Shawwal, Eid ul Adha, Muharram, Eid Milad un Nabi |
| Seasons | Summer (Apr–Sep), Winter (Nov–Feb), Spring-Autumn |

---

## 🧠 Domain Knowledge Correction

> During initial analysis, data showed high juice and 
> shake sales during Ramadan due to seasonal overlap 
> with Summer months.
>
> However, **real business knowledge confirmed this was wrong.**
> During Ramadan, Muslims fast from dawn to sunset.
> Juice and shake sales drop to near zero.
> Fruit demand spikes significantly for Iftar.
>
> **Correction applied:** Juice and shake revenue 
> redistributed to Fruits (60%) and Vegetables (40%) 
> for all 27 Ramadan days.
>
> This demonstrates a critical analyst skill:
> **Domain knowledge must validate and sometimes 
> override raw data.**

---

## 🔍 10 Business Questions Answered

### Q1 — Category Revenue vs Waste
![Category Performance](Q1_category_performance.png)

**Finding:** Fruits generated the highest revenue 
but also the highest waste rate (19.3%).
Milkshakes had the best revenue-to-waste ratio 
during summer months.

**Recommendation:** Invest in basic refrigeration 
for fruits to reduce 19% daily waste loss.

---

### Q2 — Top 5 and Bottom 5 Products
![Product Analysis](Q2_top_bottom_products.png)

**Finding:** Watermelon and Mangoes dominated summer 
revenue due to high volume and seasonal demand.
Spinach and Pomegranate were consistent 
bottom performers.

**Recommendation:** Reduce Spinach and Pomegranate 
shelf space. Redirect budget to top performers 
during peak season.

---

### Q3 — Ramadan Impact Analysis
![Ramadan Analysis](Q3_ramadan_analysis.png)

**Finding:**
- Total daily revenue: **+160.9%** vs regular days
- Vegetables spike: **+321.7%** (Iftar cooking)
- Fruits spike: **+195.0%** (Iftar breaking fast)
- Juices and Shakes: **-100%** (fasting hours)
- Daily customers: **+155.5%**

**Recommendation:** Stock triple vegetables and 
double fruits before Ramadan begins. 
Remove juices from daily order during fasting month.

---

### Q4 — Festival Daily Revenue Ranking
![Festival Revenue](Q4_festival_daily_revenue.png)

| Rank | Festival Period | Avg Daily Revenue | Revenue/Customer |
|------|----------------|-------------------|-----------------|
| 🥇 1 | Eid ul Adha | 108,908 PKR | 535 PKR |
| 🥈 2 | Eid ul Fitr Day | 87,268 PKR | 533 PKR |
| 🥉 3 | Eid ul Fitr Prep | 81,238 PKR | 517 PKR |
| 4 | Eid ul Adha Prep | 79,778 PKR | 480 PKR |
| 5 | Shawwal Season | 75,014 PKR | 496 PKR |
| 9 | Regular Day | 25,868 PKR | 383 PKR |

**Key Insight:** Eid ul Adha earns **4.2x more per day** 
than a regular day.

---

### Q5 — The Real Cost of Winter
![Seasonal Analysis](Q5_seasonal_analysis.png)

**Finding:**
- Summer daily average: **60,111 PKR**
- Winter daily average: **6,201 PKR**
- Winter is **9.7x slower** than Summer
- Opportunity loss over 90 winter days: **4,851,936 PKR**

**Surprising insight:** Winter profit margin (93%) 
is HIGHER than summer (79.6%) because perishable 
waste drops to near zero in cold weather.

---

### Q6 — Complete Waste Analysis
![Waste Analysis](Q6_waste_analysis.png)

**Finding:**
- Total annual waste loss: **2,382,375 PKR**
- Summer bleeds the most: **2,244,004 PKR** lost
- Every 100 PKR earned — 18.3 PKR thrown away
- April was the worst waste month (peak summer heat 
  combined with maximum stock)

---

### Q7 — What-If Scenario Analysis
![Scenario Analysis](Q7_whatif_waste_reduction.png)

| Scenario | Extra Annual Profit | New Margin |
|----------|-------------------|------------|
| Current State | — | 79.6% |
| 10% Waste Reduction | +238,238 PKR | 81.4% |
| **20% Waste Reduction** | **+476,475 PKR** | **83.3%** |
| 30% Waste Reduction | +714,713 PKR | 85.1% |

**How to achieve 20% reduction:**
1. Install basic refrigeration for fruits/vegetables
2. Order smaller quantities more frequently in summer
3. Reject supplier crates with poor bottom layers
4. Track daily waste per product
5. Sell slightly discounted day-old produce before full waste

---

### Q8 — Customer Value Analysis
![Customer Value](Q8_customer_value.png)

**Finding:** Festival customers don't just come more 
— they spend more per visit.
- Eid ul Adha: **535 PKR per customer**
- Regular day: **383 PKR per customer**
- Festival customers spend **1.4x more** per visit

**Recommendation:** Stock premium quality products 
before festivals. Customers are ready to spend more 
— give them better options.

---

### Q9 — Day of Week Performance
![Day Analysis](Q9_day_of_week.png)

**Finding:** Revenue distribution across weekdays 
reveals consistent patterns for staffing decisions.

**Recommendation:** Maximum fresh stock and staff 
on peak days. Reduce perishable orders on slow days.

---

### Q10 — Complete Business Calendar
![Business Calendar](Q10_business_calendar.png)

A complete 12-month data-driven action plan:

| Month | Avg Daily Revenue | Strategy |
|-------|------------------|----------|
| January | 6,195 PKR | 🔵 Low stock. Minimal staff. |
| February | 6,184 PKR | 🔵 Low stock. Minimal staff. |
| March | 18,260 PKR | 🟡 Medium stock. Ramadan prep. |
| April | 84,232 PKR | 🔴 MAXIMUM. Ramadan + Eid peak. |
| May | 65,971 PKR | 🔴 High stock. Shawwal season. |
| June | 52,808 PKR | 🟠 High stock. Eid ul Adha prep. |
| July | 59,129 PKR | 🔴 High stock. Eid ul Adha peak. |
| August | 48,857 PKR | 🟠 High stock. Late summer. |
| September | 49,884 PKR | 🟠 High stock. End of summer. |
| October | 14,059 PKR | 🟡 Medium stock. Transition. |
| November | 14,021 PKR | 🟡 Medium stock. Cooling down. |
| December | 6,221 PKR | 🔵 Low stock. Winter slowdown. |

---

## 🛠 Tools Used

| Tool | Purpose |
|------|---------|
| Python | Core analysis language |
| Pandas | Data manipulation and aggregation |
| Matplotlib | Chart creation |
| Seaborn | Chart styling |
| NumPy | Numerical calculations |
| Jupyter/Colab | Development environment |

---

## 💡 Key Business Insights Summary

1. **April is your most critical month** — Ramadan, 
   Eid ul Fitr, and start of Summer all overlap.
   Prepare 3 months in advance.

2. **Eid ul Adha beats everything** — 108,908 PKR 
   per day. Your single highest revenue period.

3. **Waste is your biggest silent cost** — 2.4M PKR 
   lost annually. More than winter's entire revenue.

4. **Winter is not a loss — it is a rest period** — 
   93% profit margin with minimal waste.
   Use winter to plan for summer.

5. **Vegetables are your Ramadan hero** — +321.7% spike.
   Never understock vegetables before Ramadan.

6. **The apple crate problem is real** — Poor supplier 
   quality in summer costs more than the discount saved.
   Always inspect bottom layers.

---

## 👤 About the Analyst

**Maaroof Hussain** — Data Analyst

This project is personal. I ran this grocery store 
for 15 years before leaving Pakistan to build a 
better future for my family. Every insight in this 
analysis comes from real experience — not just code.

I am currently building my data analyst portfolio 
and actively looking for remote opportunities.

📂 GitHub: github.com/sabri066
📧 Email: sabrimaaroof@gmail.com
🔗 LinkedIn: linkedin.com/in/maaroof-hussain

---

*"The data confirmed what experience already knew. 
But it also revealed what experience alone could never 
have measured."*
