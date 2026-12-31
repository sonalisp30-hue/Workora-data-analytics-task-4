Geospatial Data Analytics: Broadband Expansion Strategy (Zephyrlink Fibre)

Workora Data Analytics Internship — Task 4

📌 Project Overview

This project analyzes 211 sales territories across 76 Indian cities and 29 states/union territories for Zephyrlink Fibre, a home broadband provider, to identify the top three underserved markets for network expansion. Using Python (pandas, numpy, folium, branca), the workflow covers geospatial data cleaning, regional market aggregation, multi-factor opportunity scoring, sensitivity testing, and interactive spatial visualization.

📊 Key Metrics & Regional Findings

• Total Addressable Footprint: 29,962,100 households (29,962.1k) across 211 territories
• Active Subscribers & Revenue: 74,900 active customers generating ₹80.78 Crore in annual revenue
• Overall Company Penetration: 0.250% (Active Customers ÷ Total Households)

Region	Territories	Households (k)	Active Customers	Penetration	Revenue (₹ Cr)	Revenue / Household (₹)
West
	46	6,986.4	21,817	0.31%	26.76	38.30
South
	54	7,765.3	20,972	0.27%	23.78	30.62
Central
	13	1,622.2	4,058	0.25%	3.91	24.09
North
	68	9,351.6	20,762	0.22%	19.62	20.98
Northeast
	8	927.5	2,004	0.22%	1.85	19.99
East
	22	3,309.1	5,287	0.16%	4.86	14.69

📊 Key Metrics & Regional FindingsExport to Sheets

🏆 Top 3 Recommended Underserved Markets

Cities with below-average penetration (< 0.250%) were min-max normalized (0 to 1) and ranked using the composite opportunity score:
\(\text{Score}=0.4\times \text{Households}+0.3\times \text{Search\ Demand}+0.3\times (1-\text{Penetration})-0.2\times \text{Competitors}\)

Rank	City, State (Region)	Households (k)	Penetration	Composite Score	Strategic Rationale
1
	Patna, Bihar (East)	618.3	0.00%	0.844	Largest untapped market (4 territories, 0 subscribers) with high search demand (85.8) and moderate competition (3.0).
2
	Kanpur, Uttar Pradesh (North)	575.6	0.00%	0.757	Second-largest untapped household base (4 territories, 0 subscribers) paired with strong search demand (79.8).
3
	Varanasi, Uttar Pradesh (North)	196.1	0.00%	0.587	Multi-territory market (2 territories) with high demand (86.0), low competition (2.0), and proximity to Kanpur for clustered rollout.

🏆 Top 3 Recommended Underserved MarketsExport to Sheets
(Note: Manual verification excluded single-territory outlier Vellore, Tamil Nadu [0.582, 47.9k households], and a ±0.1 weight sensitivity test confirmed Patna, Kanpur, and Varanasi remain the top three viable expansion targets.)

🧹 Data Cleaning Summary (217 Raw Rows → 211 Clean Territories)

• State & City Standardization: Mapped 39 raw state variants (abbreviations, typos, "New Delhi") to 29 official states/UTs and standardized legacy city spellings (Calcutta → Kolkata, Bangalore → Bengaluru, Gurgaon → Gurugram, etc.) into 76 unique cities.
• Coordinate Validation: Corrected 3 rows with swapped Latitude/Longitude (T008, T087, T166) and imputed 2 missing coordinate pairs (T021, T174) using city-level averages.
• PIN Code Verification: Stripped internal spaces and flagged 7 incomplete/blank PIN records without guessing digits; verified all remaining PIN prefixes against Indian postal zones.
• Deduplication: Removed 6 exact duplicate rows (217 → 211 unique territories).

📂 Repository Contents

• 2-spatial-report-template.pdf — Final formatted executive spatial analysis report (PDF deliverable)
• 2-spatial-report-template.docx — Editable Word version of the spatial analysis report
• 3-geo-starter.ipynb — Complete Python notebook containing data cleaning, regional aggregations, scoring, sensitivity checks, and map generation
• territories_map.html — Interactive Folium spatial bubble map with tooltips, penetration color scale, and top-3 highlights
• zephyrlink_territories.csv — Raw dataset (217 records across Indian sales territories)
• 1-geo-analysis-guide.pdf — Task methodology and scoring guidelines
• START-HERE.txt — Task overview and submission checklist

👤 Author

• Name: SONALI SATISH PARAMSHETTY
• College / Institution: SPPU
• Program: Workora Data Analytics Internship (Task 4)
