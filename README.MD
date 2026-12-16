# Customer Segmentation RFM Analysis — KNIME Analytics Platform

Behavioral segmentation of 4,372 customers from a UK-based e-commerce store 
using RFM (Recency, Frequency, Monetary) analysis built entirely in KNIME Analytics Platform.

## Tools & Technologies
- KNIME Analytics Platform (no-code/low-code workflow)
- Dataset: UCI Online Retail (541,909 transactions, 2010-2011)
- Kaggle: https://www.kaggle.com/datasets/carrie1/ecommerce-data

---

## Workflow Overview

The complete KNIME workflow consists of 16 nodes:

![KNIME Workflow](image.png)

---

## Step-by-Step Pipeline

### 1. Data Loading & Cleaning
Loaded 541,909 transactions via CSV Reader, then filtered out rows 
with missing CustomerID (removed ~135k rows).

![Row Filter](image-1.png)

---

### 2. TotalValue Calculation
Created TotalValue column by multiplying Quantity × UnitPrice.

![Math Formula TotalValue](image-2.png)

---

### 3. Aggregation per Customer (GroupBy)
Grouped all transactions by CustomerID and calculated:
- Last purchase date (Maximum of InvoiceDate)
- Number of transactions (Count of InvoiceNo)  
- Total spend (Sum of TotalValue)

![GroupBy Groups](image-3.png)
![GroupBy Aggregation](image-4.png)

---

### 4. Recency Calculation
Calculated days since last purchase using Date&Time Difference 
with fixed reference date 2011-12-10.

![Date Difference](image-5.png)

---

### 5. Duration to Days
Converted duration (hours) to days by dividing by 24.

![Duration to Number](image-6.png)
![Math Formula Recency](image-7.png)

---

### 6. RFM Scoring (1-4 scale)
Assigned scores 1-4 for each RFM dimension using Math Formula nodes:

**R_Score** — lower recency = higher score (recent buyers score 4)

![R Score](image-8.png)

**F_Score** — higher frequency = higher score

![F Score](image-9.png)

**M_Score** — higher monetary value = higher score

![M Score](image-10.png)

**RFM_Score** — sum of all three scores (range: 3-12)

![RFM Score](image-11.png)

---

### 7. Customer Segmentation (Rule Engine)
Assigned segment labels based on RFM_Score using Rule Engine node:

| RFM Score | Segment |
|---|---|
| 11-12 | Champion |
| 9-10 | Loyal |
| 7-8 | Potential |
| 5-6 | At Risk |
| 3-4 | Lost |

![Rule Engine](image-12.png)

---

### 8. Segment Count (GroupBy)
Counted customers per segment.

![GroupBy Segment Groups](image-14.png)
![GroupBy Segment Aggregation](image-13.png)

---

## Results

![Bar Chart](image-15.png)

| Segment | Customers | Description |
|---|---|---|
| **At Risk** | ~1,200 | Largest group — stopped buying, need re-engagement campaign |
| **Potential** | ~1,100 | Second largest — can be converted to Loyal with right offer |
| **Lost** | ~820 | Hard to recover, worth trying reactivation campaign |
| **Loyal** | ~780 | Solid base of regular customers |
| **Champion** | ~460 | Smallest but most valuable — deserve VIP treatment |

---

## Key Business Insights

1. **27% of customers are At Risk** — biggest opportunity for marketing team
2. **Only 10% are Champions** — focus on protecting and rewarding them
3. **Potential segment (25%)** — easiest to convert with targeted promotions
4. **Combined At Risk + Lost = 46%** — nearly half the customer base needs attention

## Business Recommendations

- **Champions** → VIP loyalty program, early access to new products
- **Potential** → Targeted discount campaigns to increase purchase frequency  
- **At Risk** → Win-back email campaign with special offer
- **Lost** → Low-cost reactivation attempt, then remove from active marketing

---

## Project Structure

```
data.csv        — UCI Online Retail transactions (source data)
image*.png      — workflow and node configuration screenshots
README.MD
```

The KNIME workflow itself (`.knwf` export) is not in the repository yet.

## Known Limitations

- **Frequency counts invoice lines, not invoices**: Count of InvoiceNo counts every product line,
  so a customer with one order of 30 products gets F = 30. Unique count of InvoiceNo gives the
  number of orders.
- **Cancellations are not removed**: invoices starting with `C` (negative Quantity) stay in the
  data, so they lower Monetary and raise Frequency. Filtering them out leaves 4,339 customers.
