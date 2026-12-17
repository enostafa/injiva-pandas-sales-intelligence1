# ZimTech Retail Holdings - Sales Performance Management Report
 
**Prepared by:** Enos Tafa
**Assessment reference:** INJIVA-DS-DA-PANDAS-001
 
## 1. Executive summary
 
| Measure | Value |
|---|---|
| Records supplied | 20 |
| Records accepted | 17 |
| Records rejected for manual review | 3 (15%) |
| Total net revenue | $13,340.50 |
| Total gross profit | $3,255.50 |
| Overall gross profit margin | 24.40% |
| Average transaction value | $784.74 |
| Units sold | 111 |
 
**Answer to the management question** - *which city, product category and salesperson should be prioritised for future investment?*
 
* **City: Harare.** Highest net revenue ($4,239.50, 31.78% of total) and highest gross profit ($992.50).
* **Category: Computers.** Highest gross profit ($1,149.00) and a healthier margin (22.32%) than Mobile (18.80%), which has slightly higher revenue.
* **Salesperson: Mary** (all her sales are in Harare). Highest net revenue and gross profit.

## 2. Data quality findings
 
| Problem | Transactions | How it was handled |
|---|---|---|
| Dates in other formats (DD/MM/YYYY, DD-MM-YYYY) | TX002, TX005, TX008, TX012, TX015 | Converted with explicit day-first formats; logged |
| Inconsistent product names (`keyboard`, `LAPTOP`, `monitor`) | TX003, TX006, TX009 | Standardised to Title Case; originals kept in `Original_Product` |
| Negative quantity (-2) | TX009 | Rejected for manual review (possible return or entry error) |
| Missing unit price | TX012 | Rejected; **not** filled with an average or zero |
| Zero quantity, plus a 10% discount on that line | TX015 | Rejected for manual review |
 
## 3. Revenue and profitability analysis
 
* Gross revenue $14,033.00, discounts $692.50 (4.93% of gross), net revenue $13,340.50.
* Total cost $10,085.00; gross profit $3,255.50; margin 24.40% (total profit divided by total net revenue, not an average of margins).
* No transaction was loss-making.
* The five largest transactions (TX011, TX019, TX014, TX002, TX001) total $7,917.50, which is 59.35% of net revenue.
* Payment methods: Cash was used most often (7 transactions); EcoCash produced the most revenue ($5,559.00).
* Discount tiers: 0% (9 transactions) earned a 35.5% margin; 10% (3 transactions) earned 16.67%. 
## 4. Product performance
 
| Product | Net revenue | Share | Gross profit | Margin |
|---|---|---|---|---|
| Smartphone | $5,831.50 | 43.71% | $1,096.50 | 18.80% |
| Laptop | $3,903.00 | 29.26% | $853.00 | 21.85% |
| Monitor | $1,246.00 | 9.34% | $296.00 | 23.76% |
| Printer | $877.00 | 6.57% | $217.00 | 24.74% |
| Keyboard | $742.00 | 5.56% | $393.00 | 52.96% |
| Mouse | $741.00 | 5.55% | $400.00 | 53.98% |
 
* Smartphone is the top product by revenue and by profit but has the lowest margin; Smartphone, Laptop and Monitor are below the company margin of 24.40%.
* Keyboards and Mice earn margins above 50% but small revenue. Accessories are the highest-volume category (74 units).
* By category: Mobile $5,831.50 revenue / 18.80% margin; Computers $5,149.00 / 22.32%; Accessories $1,483.00 / 53.47%; Office Equipment $877.00 / 24.74%. The top three categories by gross profit are Computers ($1,149.00), Mobile ($1,096.50) and Accessories ($793.00).
 
## 5. City-level findings
 
| City | Net revenue | Share | Gross profit | Margin | Transactions |
|---|---|---|---|---|---|
| Harare | $4,239.50 | 31.78% | $992.50 | 23.41% | 5 |
| Mutare | $4,134.00 | 30.99% | $794.00 | 19.21% | 4 |
| Bulawayo | $3,724.00 | 27.91% | $804.00 | 21.59% | 3 |
| Gweru | $1,243.00 | 9.32% | $665.00 | 53.50% | 5 |
| Masvingo | no records | - | - | - | - |
 
* Mutare has almost the same revenue as Harare but a much lower margin (19.21%) because Smartphones with 10% discounts dominate its sales.
* Gweru sells mainly Keyboards and Mice: 66 units but low revenue per transaction ($248.60) and a very high margin.
* Masvingo is an operating city with **no records in this sample**. Its absence is a data gap, not evidence of zero sales.
 
## 6. Salesperson performance findings
 
| Salesperson (city) | Net revenue | Gross profit | Margin |
|---|---|---|---|
| Mary (Harare) | $4,239.50 | $992.50 | 23.41% |
| Sarah (Mutare) | $4,134.00 | $794.00 | 19.21% |
| John (Bulawayo) | $3,724.00 | $804.00 | 21.59% |
| Peter (Gweru) | $1,243.00 | $665.00 | 53.50% |
 
## 7. Recommendations
 
1. **Prioritise Harare for investment.** It leads on revenue and gross profit (evidence: section 5). Pilot extra stock and promotion there and measure for another quarter.
2. **Prioritise Computers (Laptops and Monitors) as the growth category.** It has the highest gross profit ($1,149.00) with a better margin than Mobile (section 4).
3. **Review the Smartphone discount policy.** Smartphones are 43.71% of revenue at an 18.80% margin; the two 10%-discount Smartphone sales (TX008, TX019) gave margins of about 16%. Reducing those two discounts to 5% would have added $163.00 of profit (+1.2% net revenue; margin 24.40% to 25.31%). Customers may react to smaller discounts, so test this before a full rollout.
4. **Cross-sell high-margin Accessories.** Accessories have a 53.47% margin but no sales were recorded in Bulawayo or Mutare. Test bundling Keyboards and Mice with Laptops and Smartphones.
5. **Fix data capture at source.** Use a product drop-down list, one date format (YYYY-MM-DD), and block negative or zero quantities and missing prices at entry. This removes the problems in section 2.
6. **Resolve TX009, TX012 and TX015 from source documents** and re-run the pipeline; the result could change total revenue by about -3% to +11%.
7. **Collect Masvingo data and at least 6-12 months of history** before making permanent investment decisions.
 
---
 
## 8. Dataset limitations and assumptions
 
* Only 20 transactions (17 valid) over 20 days of January 2026; one transaction per day. Results are indicative, not statistically reliable.
* No stock, returns ledger, target or competitor data; margins are **gross** margins (price less product cost only).
* Salesperson and city are perfectly linked, so their effects cannot be separated.
* Assumptions: non-ISO dates are DD/MM/YYYY; missing prices are never imputed; negative and zero quantities are excluded pending review; all values in USD; discount of 10% or more is "high" (the highest tier observed); value segments use the 1/3 and 2/3 quantiles of net revenue (provisional with n = 17).
* Product reference data (codes, reorder thresholds) is invented for the exercise.
 
## 9. Technical implementation summary
 
* **Language and libraries:** Python 3, Pandas, NumPy; no visualisation libraries.
* **Modules:** `src/validation.py` (schema checks, quality rules), `src/cleaning.py` (cleaning, rejection, audit log),
  `src/analytics.py` (financial columns, aggregations, time series, segmentation, merges), `src/pipeline.py` (orchestration and export).
* **Tests:**  automated pytest tests; all pass.
* **Integrity:** the original dictionary is preserved (`src/source_data.py`), original values are kept in `Original_*` columns and
  `rejected_records.csv`, every change is in `cleaning_log.csv`, and grouped totals reconcile to transaction totals.
* **Version control:** managed with Git; feature work on `feature/data-cleaning` merged via Pull Request.
 
---
 
## 10. Reproduction instructions
 
```bash
git clone https://github.com/enostafa/injiva-pandas-sales-intelligence1.git
cd injiva-pandas-sales-intelligence1
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1      macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -v          # runs the automated tests
python -m src.pipeline       # regenerates every CSV in data/
```
 
Open `notebooks/sales_analysis.ipynb` and choose **Run All** to see every stage with its output.
