#  Real Estate Property Valuation & Market Trends Analytics (Power BI)

## 👉 Project Overview & Objectives
This project delivers an end-to-end exploratory and business intelligence analysis of the real estate property market across diverse localities between 2009 and 2022. By leveraging Power BI data modeling, DAX measures, and interactive storytelling visuals, the dashboard translates raw transaction data into actionable investment intelligence, pricing dynamics, and market valuation benchmarking.

### Key Objectives:
- **Market Liquidity & Demand Mapping:** Analyze transaction volume across various localities to pinpoint high-velocity vs. high-value regions.
- **Valuation Realization Gap:** Quantify the variance between municipal estimated property values and actual sale prices to identify seller/buyer market conditions.
- **Long-Term Market Cycles:** Track price appreciation trajectories across property categories through macroeconomic shifts (2009–2022).
- **Architectural & Orientation Drivers:** Measure the impact of layout factors (room counts, detached vs multi-family formats, and property facing directions) on asset valuation.

---

## 📊 Dataset Architecture & Features
The analysis is powered by a real estate property transactions dataset featuring:
- `Date` / `Year`: Temporal transaction timeline (2009 – 2022).
- `Locality`: Geographic region/city (Bridgeport, Greenwich, Fairfield, Waterbury, Stamford, Norwalk, West Hartford, etc.).
- `Estimated Value`: Assessed municipal/benchmarked valuation.
- `Sale Price`: Actual finalized market closing transaction price.
- `Property` / `Residential`: Categorization (Single Family, Detached House, Duplex, Triplex, Fourplex, etc.).
- `Num_rooms` / `Num_bathrooms` / `Carpet Area`: Structural and architectural layout specifications.
- `Property Tax Rate`: Effective localized tax rate index.
- `Face`: Main entrance/facade orientation (North, South, East, West).

---

## 🛠️ Data Modeling & DAX Measures
Custom DAX measures and calculations developed for this dashboard:

```dax
-- Total Financial Volume
Total Sales = SUM('RealEstate'[Sale Price])

-- Total Deal Count / Market Liquidity
Total Transactions = COUNTROWS('RealEstate')

-- Average Benchmark & Realized Price
Avg Sale Price = AVERAGE('RealEstate'[Sale Price])
Avg Estimated Value = AVERAGE('RealEstate'[Estimated Value])

-- Absolute Price Gap (Valuation Variance)
Price Gap = [Avg Sale Price] - [Avg Estimated Value]

-- Valuation Gap Percentage
Price Gap % = 
DIVIDE(
    [Avg Sale Price] - [Avg Estimated Value],
    [Avg Estimated Value],
    0
)

-- Normalized Value Metric (Unit Rate)
Price Per SqFt = 
DIVIDE(
    SUM('RealEstate'[Sale Price]),
    SUM('RealEstate'[Carpet Area]),
    0
)
```

---

## 🔍 Core Business Insights & Visualizations

### 1. Market Liquidity & Volume Dynamics by Locality
* **Visual:** Clustered Horizontal Bar Chart (`Locality` vs. `Total Transactions`).
* **Insight:** Transaction volume is heavily concentrated in affordable markets. **Bridgeport** (~1,700 deals) and **Waterbury** (~1,500 deals) lead market liquidity, demonstrating high buyer velocity in entry-level segments.

### 2. Market Realization & Valuation Gap Analysis
* **Visual:** Line and Clustered Column Chart (`Estimated Value`, `Sale Price`, `Price Gap` by `Locality`).
* **Insight:** A persistent **seller's market** exists across all regions where `Sale Price` consistently outpaces `Estimated Value`. **Greenwich** represents the widest absolute gap (exceeding $500K premium over assessment), whereas affordable hubs reflect tightly aligned valuations.

### 3. Historical Price Trends & Market Cycles (2009–2022)
* **Visual:** Multi-Line Trend Chart (`Year` vs. `Average Sale Price` segmented by `Property Type`).
* **Insight:** The market established a multi-year bottom around **2013**, followed by an aggressive expansion cycle peaking in **2015** and **2019**. **Single Family** assets consistently maintained pricing leadership above the macro average baseline (~$400K).

### 4. Orientation & Housing Segment Valuation
* **Visual:** Clustered Column Chart (`Face` vs. `Average Sale Price` by `Residential Type`).
* **Insight:** **Detached Houses** dominate capitalization (~$700K+ average) regardless of orientation. However, orientation nuances significantly impact multi-family housing (e.g., Duplexes maximize valuation with Northern facing orientations, whereas Fourplexes capture higher returns facing East/West).

### 5. Effective Tax Rate vs. Regional Price Distribution
* **Visual:** Dual-Axis Combo Chart (`Locality` vs. `Tax Rate` & `Avg Sale Price`).
* **Insight:** Effective property tax rates remain relatively uniform across municipalities (~1.0–1.2%), proving that regional price disparities are governed by location prestige and zoning density rather than municipal tax burdens.

---


## 📬 Connect & Contact
- **LinkedIn:** [Mahmoud Al-Sharqawi](https://www.linkedin.com/in/mahmoud-al-sharqwai)
- **Portfolio:** [Mahmoud Al-Sharqawi Portfolio](https://mahmoudal-sharqwai.journoportfolio.com)
