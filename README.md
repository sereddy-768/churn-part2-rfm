# Part 2: RFM Segmentation & Retention Strategy
## D2C Customer Churn Intelligence Capstone

### Overview
Customer segmentation using RFM (Recency, Frequency, Monetary) enriched with support ticket, campaign engagement, and web activity signals. Includes a retention playbook, budget prioritisation, and 10 manual review cases.

### How to Run

```bash
pip install -r requirements.txt

# Option 1: Jupyter notebook (recommended)
jupyter notebook rfm_segmentation.ipynb

# Option 2: Run the script
python rfm_segmentation.py
```

> **Data path:** Place CSV files in `../data/` or update `DATA = '../data'` in the notebook.

### Required Outputs

| File | Description |
|---|---|
| `rfm_segmentation.ipynb` | Main segmentation notebook |
| `outputs/segments.csv` | All 3,000 customers with segment label + features |
| `outputs/retention_strategy.md` | Full retention playbook per segment |
| `outputs/manual_review_cases.md` | 10 ambiguous customer analysis |
| `outputs/manual_review_cases.csv` | Manual review customer data |
| `outputs/chart1_segment_distribution.png` | Customer & revenue share by segment |
| `outputs/chart2_rfm_scatter.png` | RFM scatter plot |
| `outputs/chart3_churn_by_segment.png` | Churn rate by segment |
| `outputs/chart4_rfm_heatmap.png` | R×F score heatmap coloured by monetary |
| `outputs/chart5_non_rfm_signals.png` | Ticket/email/session signals by segment |

### Segments Defined

| Segment | Logic | Action |
|---|---|---|
| Champions | R≥4, F≥4, M≥4 | Reward & Advocate |
| Loyal Customers | R≥3, F≥3, M≥3 | Upsell & Deepen |
| Recent Customers | R≥4, F≤2 | Activate — form the habit |
| Potential Loyalists | R≥3, F≤2, M≥2 | Nurture |
| Needs Attention | R=3, F=2 | Re-engage |
| At Risk | R≤2, F≥3, M≥3 | Win-back (15% offer) |
| Can't Lose Them | R≤2, F≥2, M≥2 | Urgent CS outreach + 20% |
| Hibernating | Low all-round | Seasonal nudge only |
| Lost | R=1, F≤1 | Last-chance then suppress |

### Non-RFM Signals Used
1. **Support ticket count + CSAT** — prevents discount sends to unhappy customers
2. **90-day web sessions** — identifies "browsing but not buying" conversion opportunities
3. **Campaign email open rate** — measures engagement responsiveness
