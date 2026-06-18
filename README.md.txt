# D2C Customer Retention Strategy using RFM Segmentation

## Project Overview

This project develops a customer retention strategy using RFM (Recency, Frequency, Monetary) analysis combined with additional behavioral and support signals.

The goal is to identify customer segments that require proactive retention attention before deploying a machine learning churn prediction model.

---

# Repository Structure

```text
.
├── data/
│
├── outputs/
│   ├── segments.csv
│   └── plots/
│       ├── segment_distribution.png
│       └── frequency_monetary_segments.png
│
├── rfm_segmentation.ipynb
├── segments.csv
├── retention_strategy.md
├── manual_review_cases.md
├── requirements.txt
└── README.md
```

---

# Dataset

The project uses the provided D2C customer dataset containing:

- Orders
- Customer profiles
- Support tickets
- Website engagement data
- Intervention history

---

# Methodology

## 1. RFM Feature Engineering

Customer-level metrics were created:

- Recency
- Frequency
- Monetary Value

---

## 2. Additional Behavioral Signals

The segmentation was enhanced using:

- Complaint Rate
- Ticket Volume
- Reopened Tickets
- Resolution Time
- Website Engagement
- Loyalty Tier
- Marketing Intervention History

---

## 3. Customer Segmentation

Customers were assigned to segments such as:

- Champions
- Loyal Customers
- High Value but Unhappy
- At Risk
- Dormant Customers
- New / Exploring
- Regular Customers

---

## 4. Retention Strategy

Each segment received a tailored retention recommendation designed to maximize business value and retention ROI.

---

# Outputs

## Notebook

`rfm_segmentation.ipynb`

Contains:

- Feature engineering
- Segmentation logic
- Visualizations
- Segment analysis

---

## Segment Dataset

`segments.csv`

Contains:

- Customer ID
- Segment Assignment
- RFM Features
- Behavioral Features

---

## Retention Strategy

`retention_strategy.md`

Contains:

- Segment descriptions
- Recommended actions
- Budget allocation strategy

---

## Manual Review Cases

`manual_review_cases.md`

Contains:

- Ten manually reviewed customer cases
- Retention decisions
- Business rationale

---

# Key Business Recommendation

Given a limited retention budget, the highest priority segment is:

**High Value but Unhappy Customers**

These customers generate significant revenue but exhibit dissatisfaction signals that indicate elevated churn risk.

Retaining these customers is expected to produce the highest return on retention investment.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook