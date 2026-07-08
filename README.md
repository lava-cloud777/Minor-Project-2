# Minor-Project-2
# SpendDNA: Decoding Financial Fingerprints 💳📊
*"Spotify Wrapped for your money."*

SpendDNA is a Python transaction analytics tool that cleans, normalizes, and analyzes 6 months of UPI/bank transaction exports (1,310 rows). It transforms messy real-world data into lifestyle insights, spend forecasts, anomaly flags, and behavioral personality profiles.

---

## 🛠️ Tech Stack & Constraints
Built under strict fintech industry constraints without black-box wrappers or automated analysis libraries:

* **Data Wrangling:** Pandas (`DataFrame`, `groupby`, `pivot_table`, `.dt`)
* **Numerical Operations:** Pure Python loops, dicts, lambdas & NumPy arrays
* **String Processing:** **100% Regex-Free** native scalar operations (`in`, `.replace()`, `.strip()`)
* **Visual Output:** Pure ASCII/text terminal formatting

---

## 🚀 Key Features

1. **Transaction Parser:** Handles duplicates, 4 mixed date formats, and 3 currency notation styles without regex.
2. **Merchant Normalization Engine:** Maps chaotic descriptions (e.g., `BUNDL Tech P L` ➔ `Swiggy`) to 29 canonical brands using native Python string lookups.
3. **Category Tagger & Macro Metrics:** Groups vendors into 12 lifestyle categories and computes cash-flow statistics (credits, debits, savings rate).
4. **Time-of-Day Dynamics:** Tracks late-night meal orders (9 PM – 2 AM) and monthly trends.
5. **Statistical Anomaly Detector:** Hand-calculates category standard deviations and $Z$-scores ($Z > 2.0$).
6. **Spending Archetypes Engine:** Flags behavioral profiles (`THE FOODIE`, `THE SHOPAHOLIC`, `THE LATE-NIGHT SNACKER`, `THE YOLO SPENDER`).
7. **Pure NumPy Forecast:** Predicts next month's category spend using a 3-month rolling mean.

---

## 🖥️ Sample Terminal Output

```text
------------------------------------------------------------------
 SpendDNA REPORT  -  RAHUL SHARMA
 6 months  -  1,310 transactions  -  Jan to Jun 2024
------------------------------------------------------------------

 EXECUTIVE SUMMARY
    Total credits     : Rs. 509,774
    Total debits      : Rs. 1,678,901
    Net change        : Rs. -1,169,127    (overspending)
    Savings rate      : -229.3%        (BURNING SAVINGS)
    Transactions      : 1,310
    Unique vendors    : 29

 TOP CATEGORIES (% of debit total)
    E-commerce        ####################### 35.4%   Rs. 593,889
    Investments       ###############         23.3%   Rs. 391,224
    Food Delivery     #########               14.4%   Rs. 241,743
    Rent              #######                 11.1%   Rs. 186,000
    Restaurants       ##                      4.3%    Rs. 72,130

 TOP VENDORS
    Amazon            Rs. 328,530      (86 orders)
    Zerodha           Rs. 210,000      (14 orders)
    Flipkart          Rs. 177,510      (47 orders)
    Restaurants       Rs. 117,737      (73 orders)
    Rent              Rs. 108,000      (6 orders)

 TIME-OF-DAY PATTERNS
    Food Delivery peaks: 21:00 - 01:00  (18.3% of orders)
    Cafe peaks:          09:00 - 11:00  (morning runs)
    Quick Commerce:      evenly distributed

 TOP ANOMALIES (3+ stddev from category mean)
    16 Feb - Amazon       Rs. 43,472   (z = 4.2)
    22 Apr - Zerodha      Rs. 39,268   (z = 3.9)
    05 May - Swiggy       Rs. 3,680    (z = 3.8)

 RAHUL'S SPENDING ARCHETYPES
    -> THE FOODIE            (17.5% on food)
    -> THE QUICK COMMERCE    (4.4% on Q-com)
    -> THE SHOPAHOLIC        (35.4% on e-commerce)
    -> THE INVESTOR          (23.3% on SIPs)
    -> THE LATE-NIGHT SNACKER (18.3% food after 9 PM)
    -> THE YOLO SPENDER      (savings rate -229.3%)
------------------------------------------------------------------
 KEY INSIGHTS
    1. Rahul is burning through his savings at Rs. 194,855 per month.
    2. 18.3% of his food delivery matches late night lifestyle patterns.
    3. Discretionary consumption items dominate his current monthly cash metrics.
------------------------------------------------------------------
