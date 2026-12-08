# On-Campus VR Gaming Zone: Market Research & Operations Turnaround (IIT Hyderabad)

> **Role:** Market Research, Product Strategy & Operations Modeling  
> **Stack:** Python (`pandas`, `matplotlib`), SQL, Google Forms, Service Operations Design  
> **Portfolio Case Study:** [Read the full write-up on Notion](https://app.notion.com/p/4309dcddf9d380819ab7fcb5b9d2ef02?source=copy_link)

---

## Executive Summary
On-campus recreational facilities often fail not from a lack of interest, but from a mismatch between commercial operating hours/pricing and hostel student routines. Using primary campus research at **IIT Hyderabad** (Google Forms via email/WhatsApp + direct peer outreach), this project identifies why students treat VR as a one-time novelty and models a **6-lever operational turnaround** to convert curiosity into repeat habit.

**Core Finding:** Lowering per-person pricing from commercial rates (₹140–₹150/hr) into the student budget band (**₹70–₹100/hr**) while shifting to **multiplayer squad bundles**, **4:00 PM – 4:00 AM hours**, and **₹30 sealed refreshment add-ons** increases modeled **average revenue per slot by +58.9% (₹182.50 to ₹290.00)** alongside major gains in on-time turnarounds and customer satisfaction.

*(Note: Primary consumer requirements—4 PM–4 AM demand, ₹70–₹100/hr WTP, mobile booking, multiplayer/GTA/Minecraft demand, hygiene, ventilation, and refreshments—come directly from IIT Hyderabad campus outreach. The 14-day pre/post operational log is a structured simulation benchmark built to quantify unit economics and operational trade-offs.)*

---

## 1. Key Insights from Primary Campus Research

| Dimension | Finding from IITH Student Outreach | Operational Implication |
| :--- | :--- | :--- |
| **True Demand Window** | Peak demand runs **4:00 PM – 4:00 AM** (spikes right after 4:00 PM & 5:30 PM classes; 45% post-class, 35% prime night, 20% late night). | Cut idle daytime overhead; split shifts into Post-Class Rush (4:00–8:30 PM) and Hostel Night Blocks (8:30 PM–4:00 AM). |
| **Willingness-to-Pay** | Strict **₹70 – ₹100/hr** ceiling (sample mean: **₹83.5/hr**). | Replace flat ₹150/hr solo rates with ₹70 happy hours and ₹80–₹100 squad tiers. |
| **Top Friction Drivers** | **95%** want mobile slot booking, **90%** want hygienic accessories, **90%** want refreshments, **85%** cite ventilation. | Deploy zero-code mobile slots with a 10-min wipe-down buffer, PU-leather/disposable covers, directional airflow, and sealed snacks. |
| **Content & Social Pull** | **80%** prefer multiplayer; **85%** specifically requested **Minecraft VR** or **GTA V VR**. | Shift library from solo tech demos to LAN multiplayer and recognizable open-world titles. |

### Visual Analysis

**Hourly Demand Distribution (4:00 PM – 4:00 AM)**  
![Demand Curve](fig1_demand_curve.png)

**Top Campus Requirements Driving Repeat Visits**  
![Pain Points](fig2_pain_points.png)

**Student Willingness-to-Pay Band (₹70–₹100/hr)**  
![WTP Distribution](fig3_wtp_distribution.png)

---

## 2. Modeled Operational Impact (Pre vs. Post Redesign)

![Pre vs Post Impact](fig4_pre_post_impact.png)

| KPI | Pre-Modification Baseline | Post-Modification Model | Shift |
| :--- | :---: | :---: | :---: |
| **Mobile Slot Adoption** | 0.0% | 87.5% | +87.5 pp |
| **Multiplayer Group Share** | 25.0% | 75.0% | +50.0 pp |
| **Average Group Size** | 1.25 players | 2.75 players | +120% |
| **On-Time Slot Starts** | 25.0% | 87.5% | +62.5 pp |
| **Avg. Revenue per Slot** | ₹182.50 | ₹290.00 | +58.9% |
| **Average CSAT (out of 5)** | 2.63 | 4.63 | +2.00 pts |

---

## 3. How to Run Locally
```bash
git clone [https://github.com/YOUR_USERNAME/iith-vr-zone-market-research-ops.git](https://github.com/YOUR_USERNAME/iith-vr-zone-market-research-ops.git)
cd iith-vr-zone-market-research-ops
pip install -r requirements.txt
python analyze_vr_zone.py
