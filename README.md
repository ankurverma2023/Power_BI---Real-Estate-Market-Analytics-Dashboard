# Power_BI---Real-Estate-Market-Analytics-Dashboard
A 5-page interactive Power BI dashboard analysing 300,000 real property listings across Canada, USA, UK, India, and Australia. Every figure is computed directly from the raw CSV dataset.

## Pages
| Page | Title | Key Visuals |
|------|-------|-------------|
| 1 | Executive Summary | 5 KPI cards, avg price by country bar, listing donut, property type bar |
| 2 | Price Analysis | Top 10 cities, price tier distribution, country x type heatmap |
| 3 | Rental & Investment | Yield by country, yield donut, rent bar, yield vs price scatter |
| 4 | Property Features | Amenity heatmap, furnishing donut, age group bar, bedroom/bathroom |
| 5 | AI Deep Dive | Decomposition Tree, Key Influencers (what drives below-avg yield?) |

## Key Metrics (Verified)
| Metric | Value |
|--------|-------|
| Total Properties | 300,000 |
| Avg Listing Price | $760,217 |
| Avg Rental Yield | 8.00% |
| High Yield (>10%) | 107,138 (35.71%) |
| Total Annual Rent | $9.37B |
| Price/Sqft | $457.16 |
| YoY Price Growth | 5.00% |

## DAX Measures (17 total)
```dax
Total Properties   = COUNTROWS(real_estate)
Avg Price          = AVERAGE(real_estate[price])
Avg Rental Yield   = AVERAGE(real_estate[rental_yield])
High Yield Props   = CALCULATE([Total Properties], real_estate[rental_yield] > 10)
High Yield %       = DIVIDE([High Yield Properties], [Total Properties], 0)
Total Annual Rent  = SUMX(real_estate, real_estate[monthly_rent] * 12)
Gym %              = DIVIDE(CALCULATE([Total Properties],real_estate[gym]=1),[Total Properties],0)
```
## Calculated Columns (6 total)
Price Tier, Yield Category, Age Group, Amenity Count, Annual Rent, Floor Tier
## Key Insight
> High price does NOT drive high yield (r = 0.0007). Excellent yield (>=12%) exists in every country, property type, and furnishing level. Filter by yield range — not category.
## Files
```
real-estate-powerbi/
├── RealEstate_Dashboard.pbix   # Power BI project file
├── real_estate.csv              # Source dataset (300K rows)
├── README.md                   # This file
└── screenshots/
    ├── page1_executive_summary.png
    ├── page2_price_analysis.png
    ├── page3_rental_investment.png
    ├── page4_property_features.png
    └── page5_ai_deep_dive.png
```
## Tech Stack
- **Tool:** Power BI Desktop (latest)
- **Language:** DAX
- **Data:** CSV — 300,000 rows, 25 columns
- **AI Visuals:** Decomposition Tree, Key Influencers
- **Charts:** Bar, Donut, Scatter, Matrix Heatmap, Table
---
If this project helped you, please star the repo!

