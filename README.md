# Diagnosing Failed Delivery Orders: Cancellation Patterns & H3 Hex Clustering

An exploratory data analysis of ride-hailing/delivery orders that **did not complete**. It answers four questions: *why* orders fail, *when* they fail, *how long* customers wait before cancelling, and *where* failures cluster geographically.

**Tools:** Python · Pandas · NumPy · Matplotlib/Seaborn · H3 · Folium

---

## Project goal

When a customer taps "Order", the matching system searches for drivers and sends them offers. For orders where the customer never got their order, this project investigates the matching metrics to find where the process breaks down, and what could be improved.

## Key findings

| Question | Finding |
|---|---|
| Biggest failure category | Cancelled by client **before** a driver is assigned (**42.0%**, 4,496 orders) |
| Overall driver of failure | ~**74%** of failures never got a driver, so matching and supply is the core problem |
| Worst hours | **08:00** (1,082 fails), then **21:00 to 00:00** |
| Hour patterns | Night = "no driver" failures; midday = cancellations *after* assignment |
| Customer patience | ~1.5 to 2 min without a driver; ~3 min with a driver |
| ETA | Peaks in the morning rush (~10.6 min at 08:00) and evening commute (~8.7 min at 17:00) |
| Geography | **24 of 144** H3 hexes hold 80% of failures; the top 6 alone hold ~46% |

### 1. Failure reasons
![Failure reasons](images/01_failure_reasons.png)

### 2. Failures by hour (counts and within-hour share)
![Failures by hour](images/02_failures_by_hour.png)

### 3. Time to cancellation (outliers removed with the IQR rule, per group)
![Outlier removal](images/03a_outlier_removal.png)
![Average cancellation time by hour](images/03b_avg_cancel_time_by_hour.png)



The interactive map (`hex_map.html`) is generated when you run the notebook. Open it in a browser; hexes are coloured by number of fails and the 80% set is outlined in black.

## Methodology

1. **Inspect first:** shape, dtypes, nulls, duplicates, value ranges.
2. **Treat structural nulls correctly:** ETA exists only when a driver was assigned, and cancellation time only for cancelled orders. These were **filtered, not filled with 0**, to avoid distorting averages.
3. **Feature engineering:** `hour` from the time string; a readable `failure_reason` combining order status and driver assignment.
4. **Counts *and* shares by hour:** counts show when failure volume peaks; shares show which hours have an unusual *mix* of reasons.
5. **Outliers:** IQR rule (Q3 + 1.5 x IQR) applied separately to with-driver and without-driver cancellations (320 rows removed, 4.4%).
6. **Geospatial:** coordinates converted to H3 resolution-8 cells, ranked by order count, and accumulated to find how many hexes cover 80% of orders.

## Data

Two CSV files in `data/`:

- `data_orders.csv`: one row per failed order (`order_datetime`, coordinates, `m_order_eta`, `order_gk`, `order_status_key` [4 = cancelled by client, 9 = rejected by system], `is_driver_assigned_key`, `cancellations_time_in_seconds`).
- `data_offers.csv`: maps `order_gk` to `offer_id` (one row per offer sent to a driver).

Data notes: the timestamp is time of day only (no date), and every order is a failure.

## Repository structure

```
.
├── README.md
├── Analysis_Notebook.ipynb   # full analysis, with outputs
├── data/
│   ├── data_orders.csv
│   └── data_offers.csv
├── hex_map.html/
└── images/                                  
```

## How to run

```bash
git clone https://github.com/chaitanyaamayekar/DoorDash-delivery-failure-analysis/.git
cd DoorDash-delivery-failure-analysis
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook doordash_failed_orders_analysis.ipynb
```

Note: H3 v4 is required (`pip install h3`). Older v3 uses different function names.

## Limitations

- Time of day only, so no weekday or trend analysis.
- Only failed orders are included (selection bias); failure *rates* per hour or hex cannot be computed without successful orders.
- Small samples in early-morning hours (04:00 to 06:00), so those percentages are noisy.
- Explanations of causes (rush hour, night-time driver shortage) are hypotheses supported by patterns, not proven causation.


## Author

Chaitanya Mayekar · [LinkedIn](https://linkedin.com/in/chaitanyamayekar21) · [GitHub](https://github.com/chaitanyaamayekar)
