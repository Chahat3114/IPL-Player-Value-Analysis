# IPL Player Value Analysis & Auction Efficiency Dashboard

A data analysis project that evaluates whether IPL franchises got value for money in player auctions (2014–2020) by combining on-field performance with auction price into a custom **Value Index** — and visualizing the results in an interactive Power BI dashboard.

---

## Business Problem

IPL franchises spend crores of rupees in player auctions every year, but auction price is driven largely by reputation, recent form, and bidding wars — not always by sustained performance. This project asks:

- Which players delivered the most performance per crore spent?
- Which players were overpriced relative to their output?
- Does player role (Batsman / Bowler / All-Rounder) affect auction efficiency?

---

## Data Sources

| File | Description | Rows |
|---|---|---|
| `matches.csv` | IPL match-level data (2008–2024) | 1,095 |
| `deliveries.csv` | Ball-by-ball data for every match | 260,920 |
| `Auction.xlsx` | Player auction price by year, team, and role (2014–2020) | 56 |

Source: publicly available IPL datasets on Kaggle.

---

## Methodology

1. **Filtering** — Matches and deliveries were filtered down to the 2014–2020 window to align with available auction data.
2. **Performance aggregation** — Batting (runs, strike rate) and bowling (wickets, economy) stats were calculated per player from 99,000+ filtered deliveries.
3. **Entity resolution** — Player names differed in format between the auction data (full names) and performance data (initials, e.g. "GJ Maxwell" vs "Glenn Maxwell"). This was resolved using fuzzy string matching (`RapidFuzz` / `thefuzz`), matching all 56 auctioned players to their performance records.
4. **Value Index calculation** — A custom metric was designed to measure performance relative to price:

   ```
   Batting Value Index = Runs Scored / Auction Price (Cr)
   Bowling Value Index = Wickets Taken / Auction Price (Cr)
   Value Index = Batting Value Index + Bowling Value Index
   ```

   **Note on naming:** This is intentionally called a *Value Index*, not "ROI." True ROI requires a return that can be negative (e.g. financial loss); since on-field performance and auction price are both always positive, this index is always positive by construction. It measures *performance efficiency per crore spent*, not return on investment in the financial sense.

5. **Deduplication** — Players auctioned in multiple years were collapsed to their single best Value Index entry to avoid duplicate rows in the final dataset.

---

## Key Findings

- **David Warner** delivered the highest Value Index (694), scoring 3,819 runs for a relatively modest ₹5.5 Cr — the most efficient auction buy in the dataset.
- Specialist **batsmen delivered ~3.5x higher average Value Index** than bowlers, suggesting franchises get more performance-per-crore from top-order batting investments than from bowling all-rounders.
- Several high-priced all-rounders and bowlers (₹10+ Cr) showed low Value Index scores relative to cheaper alternatives, indicating premium pricing isn't always justified by output.

---

## Power BI Dashboard

The dashboard includes 7 interactive visuals:

- **KPI cards** — Best Value Player, Total Auction Spend, Average Value Index, Most Overpriced Player
- **Top 10 Players by Value Index** (bar chart)
- **Average Value Index by Player Type** (Batsman / Bowler / All-Rounder / Wicket Keeper)
- **Auction Price vs Performance scatter plot** with trend line and DAX-driven color categorization (Best Value / Neutral / Overpriced)
- **Detail table** with full player-level breakdown
- **Type slicer** for interactive filtering

![Dashboard Preview](dashboard_preview.png)

---

## Tech Stack

- **Python**: Pandas, NumPy, Matplotlib, Seaborn, RapidFuzz
- **Power BI**: DAX measures, KPI cards, scatter plot with trend line, slicers
- **Jupyter Notebook** for analysis and Power BI Desktop for visualization

---

## Repository Structure

```
├── ipl_value_index_analysis.ipynb     # Full analysis notebook
├── ipl_value_index_final.csv          # Final exported dataset (used in Power BI)
├── IPL_Value_Dashboard.pbix           # Power BI dashboard file
├── dashboard_preview.png              # Dashboard screenshot
└── README.md
```

---

## How to Run

1. Clone the repository
2. Install dependencies:
   ```
   pip install pandas numpy matplotlib seaborn thefuzz rapidfuzz openpyxl
   ```
3. Open `ipl_value_index_analysis.ipynb` in Jupyter Notebook and run all cells
4. Open `IPL_Value_Dashboard.pbix` in Power BI Desktop to explore the interactive dashboard

---

## Limitations

- Auction data covers only 56 players (a subset of all IPL auction transactions), and only 43 had matchable performance data — the analysis is illustrative of methodology, not a complete league-wide audit.
- The Value Index is a simple performance-per-price ratio. A more advanced version of this project could model *expected* auction price from performance (e.g. via regression) and measure deviation from that prediction — a natural next step with a larger dataset.
