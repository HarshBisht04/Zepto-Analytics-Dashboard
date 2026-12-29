# Zepto Quick-Commerce — Product & Pricing Analytics Dashboard

An interactive **Microsoft Excel** dashboard built to analyze **1,830 unique SKUs** across pricing segments, discount tiers, savings impact, and inventory availability.

![Zepto Dashboard](zepto_dashboard.png.png)

## Key Metrics
- **Total Unique SKUs:** 1,830 (after deduplication)
- **Average Discount:** 7.81%
- **Average Selling Price:** ₹137.51
- **Average Savings / Item:** ₹14.44
- **Inventory Split:** 88.09% In Stock | 11.91% Out of Stock

## Tools & Features Used
- **Data Cleaning:** Removed duplicate records, standardized `outOfStock` flags, and prepared structured Excel Table (`Master_Data`).
- **Dynamic Formulas:** Engineered `Savings INR`, `Discount Tier`, and `Price Segment` using nested `IF` formulas.
- **Analysis:** Built **5 linked Pivot Tables** on the `Calculation` sheet.
- **Interactivity:** 4 dynamic Pivot Charts, KPI cards, and cross-connected **Slicers** (`Price Segment`, `outOfStock`).

## Key Insights
- **Catalog Mix:** Mid-Range (`₹50–₹150`) leads with **815 SKUs**, followed by Premium (`>₹150`) with **582 SKUs**, and Budget (`<₹50`) with **433 SKUs**.
- **Discount Impact:** High-discount items (`>20%`) drive **₹79.02** in average savings per unit, compared to **₹24.88** (`11–20%`) and **₹11.36** (`1–10%`).
- **Top Savings Drivers:** *Borges Extra Light Olive Oil Bottle* (**₹1,201**) and *Pampers Pants - Large* (**₹700**) generate the highest per-item savings.
