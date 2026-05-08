# Data Analytics Masterclass
## Breaking Into a New Market: Iowa Liquor Sales

**Dataset:** `bigquery-public-data.iowa_liquor_sales`  
**Estimated Time:** 60 minutes  
**Skill Level:** Intermediate SQL

---

## The Setup

A craft whiskey vendor based outside Iowa wants to expand into the state. They make a mid-premium whiskey line — priced between budget and luxury. Their sales team is small. They can't walk into every store in Iowa. They need to know where to focus.

Your job as the analyst: turn a vague "where do we go?" into a specific, ranked list of stores — with data to back it up.

---

## The Problem, Tiered

### Tier 1 — What does the Iowa whiskey market look like?
How much is being sold, where is it concentrated, and what does a typical store's buying behavior actually look like?

### Tier 2 — Which stores should we call first?
Find stores that are already buying whiskey in our price range but have never ordered from this vendor.

### Tier 3 — Of those stores, which ones are actually worth pursuing?
Not every store on that list is equal. Prioritize the ones that have been buying more over time — not less.

---

## Step 1: Profile the Data (Always Do This First)

Before writing a single analytical query, understand what you're working with. One row in this dataset = one product ordered by one store on one date at a specific volume and price.

```sql
-- What's the shape of this data?
SELECT
  COUNT(*) AS total_rows,
  COUNT(DISTINCT store_number) AS unique_stores,
  COUNT(DISTINCT vendor_name) AS unique_vendors,
  COUNT(DISTINCT item_description) AS unique_products,
  MIN(date) AS earliest_date,
  MAX(date) AS latest_date,
  ROUND(SUM(sale_dollars) / 1e6, 1) AS total_sales_millions
FROM `bigquery-public-data.iowa_liquor_sales.sales`
WHERE EXTRACT(YEAR FROM date) >= 2019;
```

**How to read this output:**
Look at `unique_stores` — this is your universe of potential targets. Look at `total_sales_millions` — this tells you if the market is worth entering. The date range confirms how fresh the data is. If `earliest_date` is more than a year old, flag it before presenting to a stakeholder.

---

## Tier 1: Understand the Market

### Query 1A — Is the whiskey market growing or shrinking?

```sql
SELECT
  EXTRACT(YEAR FROM date) AS year,
  ROUND(SUM(sale_dollars) / 1e6, 2) AS whiskey_sales_millions,
  COUNT(DISTINCT store_number) AS stores_buying,
  ROUND(SUM(bottles_sold)) AS total_bottles,
  ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) AS avg_price_per_bottle
FROM `bigquery-public-data.iowa_liquor_sales.sales`
WHERE LOWER(category_name) LIKE '%whisky%'
   OR LOWER(category_name) LIKE '%whiskey%'
   OR LOWER(category_name) LIKE '%bourbon%'
   OR LOWER(category_name) LIKE '%scotch%'
GROUP BY year
ORDER BY year;
```

**How to read this output:**
- **`whiskey_sales_millions` trend** → Is revenue growing YoY? If yes, this is a growing market worth entering.
- **`stores_buying` trend** → Is the growth coming from more stores, or the same stores buying more? Growing store count = market expanding. Flat store count + growing revenue = existing stores stocking up.
- **`avg_price_per_bottle`** → Is it moving up or down? If price per bottle is rising, consumers are trading up — good news for a mid-premium vendor.

**What to flag to a stakeholder:**  
If revenue grew but `stores_buying` stayed flat, you're not seeing market expansion — you're seeing concentration. That's a risk if you rely on a handful of large stores.

---

### Query 1B — Where is the market geographically concentrated?

```sql
SELECT
  county,
  city,
  COUNT(DISTINCT store_number) AS num_stores,
  ROUND(SUM(sale_dollars) / 1e6, 2) AS whiskey_sales_millions,
  ROUND(SUM(sale_dollars) / COUNT(DISTINCT store_number) / 1e3, 1) AS avg_store_spend_thousands,
  RANK() OVER (ORDER BY SUM(sale_dollars) DESC) AS revenue_rank
FROM `bigquery-public-data.iowa_liquor_sales.sales`
WHERE (LOWER(category_name) LIKE '%whisky%'
    OR LOWER(category_name) LIKE '%whiskey%'
    OR LOWER(category_name) LIKE '%bourbon%'
    OR LOWER(category_name) LIKE '%scotch%')
  AND EXTRACT(YEAR FROM date) >= 2022
GROUP BY county, city
ORDER BY whiskey_sales_millions DESC
LIMIT 20;
```

**How to read this output:**
- **`revenue_rank`** → Top 5 cities are where you send the sales team first. This is where the volume lives.
- **`avg_store_spend_thousands`** → Compare cities. A city with 2 stores and high average spend is more interesting than a city with 20 stores and low average spend — it means each store is a serious buyer.
- **The gap between rank 1 and rank 5** → If Des Moines is 10x Cedar Rapids, the market is very concentrated. That's both opportunity (big prize) and risk (limited diversification).

---

### Query 1C — What does a typical store's buying behavior look like?

```sql
WITH store_annual AS (
  SELECT
    store_number,
    store_name,
    city,
    EXTRACT(YEAR FROM date) AS year,
    ROUND(SUM(sale_dollars), 2) AS annual_whiskey_spend
  FROM `bigquery-public-data.iowa_liquor_sales.sales`
  WHERE (LOWER(category_name) LIKE '%whisky%'
      OR LOWER(category_name) LIKE '%whiskey%'
      OR LOWER(category_name) LIKE '%bourbon%'
      OR LOWER(category_name) LIKE '%scotch%')
    AND EXTRACT(YEAR FROM date) = 2023
  GROUP BY store_number, store_name, city, year
),

X AS
(SELECT
  NTILE(4) OVER (ORDER BY annual_whiskey_spend) AS spend_quartile,
  * FROM store_annual)

SELECT
spend_quartile,
  COUNT(*) AS store_count,
  ROUND(MIN(annual_whiskey_spend)) AS min_spend,
  ROUND(MAX(annual_whiskey_spend)) AS max_spend,
  ROUND(AVG(annual_whiskey_spend)) AS avg_spend,
  ROUND(APPROX_QUANTILES(annual_whiskey_spend, 2)[OFFSET(1)]) AS median_spend
FROM X
GROUP BY spend_quartile
ORDER BY spend_quartile;
```

**How to read this output:**
- **Quartile 4 (top 25%)** → These are the big buyers. The median spend tells you what a "good" store actually looks like in dollar terms.
- **Quartile 1 (bottom 25%)** → These stores exist but probably aren't worth a cold call for a new vendor. The effort-to-revenue ratio is bad.
- **The spread between Q2 and Q4** → If Q4 median is 5x Q2 median, the market is very top-heavy. You need a clear criteria for which tier you're targeting before building your gap list.

**Decision this unlocks:**  
Define your target store profile. For our vendor: Quartile 3 and above — stores spending enough to be serious buyers, but not so dominant they already have exclusive supplier relationships.

---

## Tier 2: Find the Gap

### Query 2A — All stores already buying whiskey in our price tier

Our vendor sells mid-premium whiskey — approximately $20–$45 retail per bottle. At wholesale (what stores pay), that translates to roughly $15–$35 per bottle.

```sql
WITH target_stores AS (
  SELECT
    store_number,
    store_name,
    city,
    county,
    COUNT(DISTINCT invoice_line_no) AS whiskey_orders,
    ROUND(SUM(sale_dollars)) AS total_whiskey_spend,
    ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) AS avg_price_per_bottle
  FROM `bigquery-public-data.iowa_liquor_sales.sales`
  WHERE (LOWER(category_name) LIKE '%whisky%'
      OR LOWER(category_name) LIKE '%whiskey%'
      OR LOWER(category_name) LIKE '%bourbon%'
      OR LOWER(category_name) LIKE '%scotch%')
    AND EXTRACT(YEAR FROM date) >= 2022
  GROUP BY store_number, store_name, city, county
  HAVING 
    ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) BETWEEN 15 AND 35  -- our price tier
    AND SUM(sale_dollars) > 5000  -- exclude trivially small buyers
)
SELECT *
FROM target_stores
ORDER BY total_whiskey_spend DESC;
```

**How to read this output:**
- **`avg_price_per_bottle`** → This is the filter that matters. Stores whose average is in your price range are already in the habit of buying products like yours. They're not bottom-shelf-only buyers.
- **`whiskey_orders`** → High order frequency means this store restocks regularly. That's better than one large one-time order.
- **Row count** → This is your total addressable universe before removing existing customers.

---

### Query 2B — Remove stores already buying from our vendor (Anti-join)

Replace `'YOUR VENDOR NAME'` with the actual vendor name from the dataset.

```sql
WITH target_stores AS (
  SELECT
    store_number,
    store_name,
    city,
    county,
    ROUND(SUM(sale_dollars)) AS total_whiskey_spend,
    ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) AS avg_price_per_bottle
  FROM `bigquery-public-data.iowa_liquor_sales.sales`
  WHERE (LOWER(category_name) LIKE '%whisky%'
      OR LOWER(category_name) LIKE '%whiskey%'
      OR LOWER(category_name) LIKE '%bourbon%'
      OR LOWER(category_name) LIKE '%scotch%')
    AND EXTRACT(YEAR FROM date) >= 2022
  GROUP BY store_number, store_name, city, county
  HAVING 
    ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) BETWEEN 15 AND 35
    AND SUM(sale_dollars) > 5000
),
existing_customers AS (
  SELECT DISTINCT store_number
  FROM `bigquery-public-data.iowa_liquor_sales.sales`
  WHERE LOWER(vendor_name) LIKE '%heaven hill%'  -- replace with your vendor
    AND EXTRACT(YEAR FROM date) >= 2022
)
SELECT t.*
FROM target_stores t
LEFT JOIN existing_customers e ON t.store_number = e.store_number
WHERE e.store_number IS NULL  -- keep only stores NOT already buying from us
ORDER BY total_whiskey_spend DESC;
```

**How to read this output:**
- **The row count after the anti-join** → This is your gap. Every store on this list buys whiskey in your price range and has never ordered from you. That's your cold call universe.
- **`LEFT JOIN ... WHERE e.store_number IS NULL`** → This is the anti-join pattern. Memorize it. It answers "show me everything in A that doesn't exist in B." You'll use this constantly in analytics — churn analysis, gap identification, coverage reports.
- **If the gap is very small** → It might mean the vendor already has strong market penetration (unlikely for a new entrant) or the price filter is too narrow. Check by removing the price filter and see if the store count changes dramatically.

---

## Tier 3: Prioritize the Targets

### Query 3 — Rank gap stores by growth trajectory

Not every store on the gap list deserves the same attention. A store buying $50K/year of whiskey that grew 30% last year is worth more of your time than a $50K store that's been declining for two years.

```sql
WITH gap_stores AS (
  -- Same gap store logic from Query 2B — abbreviated here
  WITH target_stores AS (
    SELECT store_number, store_name, city, county,
      ROUND(SUM(sale_dollars)) AS total_whiskey_spend,
      ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) AS avg_price_per_bottle
    FROM `bigquery-public-data.iowa_liquor_sales.sales`
    WHERE (LOWER(category_name) LIKE '%whisky%'
        OR LOWER(category_name) LIKE '%whiskey%'
        OR LOWER(category_name) LIKE '%bourbon%'
        OR LOWER(category_name) LIKE '%scotch%')
      AND EXTRACT(YEAR FROM date) >= 2021
    GROUP BY store_number, store_name, city, county
    HAVING ROUND(SUM(sale_dollars) / SUM(bottles_sold), 2) BETWEEN 15 AND 35
       AND SUM(sale_dollars) > 5000
  ),
  existing_customers AS (
    SELECT DISTINCT store_number
    FROM `bigquery-public-data.iowa_liquor_sales.sales`
    WHERE LOWER(vendor_name) LIKE '%heaven hill%'
      AND EXTRACT(YEAR FROM date) >= 2021
  )
  SELECT t.store_number, t.store_name, t.city, t.county
  FROM target_stores t
  LEFT JOIN existing_customers e ON t.store_number = e.store_number
  WHERE e.store_number IS NULL
),
yearly_spend AS (
  SELECT
    s.store_number,
    EXTRACT(YEAR FROM s.date) AS year,
    ROUND(SUM(s.sale_dollars)) AS annual_whiskey_spend
  FROM `bigquery-public-data.iowa_liquor_sales.sales` s
  INNER JOIN gap_stores g ON s.store_number = g.store_number
  WHERE (LOWER(s.category_name) LIKE '%whisky%'
      OR LOWER(s.category_name) LIKE '%whiskey%'
      OR LOWER(s.category_name) LIKE '%bourbon%'
      OR LOWER(s.category_name) LIKE '%scotch%')
    AND EXTRACT(YEAR FROM s.date) IN (2021, 2022, 2023)
  GROUP BY s.store_number, year
),
with_growth AS (
  SELECT
    store_number,
    year,
    annual_whiskey_spend,
    LAG(annual_whiskey_spend) OVER (PARTITION BY store_number ORDER BY year) AS prior_year_spend,
    ROUND(
      (annual_whiskey_spend - LAG(annual_whiskey_spend) OVER (PARTITION BY store_number ORDER BY year))
      / NULLIF(LAG(annual_whiskey_spend) OVER (PARTITION BY store_number ORDER BY year), 0) * 100,
      1
    ) AS yoy_growth_pct
  FROM yearly_spend
)
SELECT
  g.store_name,
  g.city,
  g.county,
  w2023.annual_whiskey_spend AS spend_2023,
  w2023.yoy_growth_pct AS growth_2023_vs_2022,
  w2022.yoy_growth_pct AS growth_2022_vs_2021,
  ROUND(
    (w2023.annual_whiskey_spend / 1000) * (1 + COALESCE(w2023.yoy_growth_pct, 0) / 100)
  ) AS priority_score,
  RANK() OVER (ORDER BY 
    (w2023.annual_whiskey_spend / 1000) * (1 + COALESCE(w2023.yoy_growth_pct, 0) / 100) DESC
  ) AS call_priority_rank
FROM gap_stores g
LEFT JOIN with_growth w2023 ON g.store_number = w2023.store_number AND w2023.year = 2023
LEFT JOIN with_growth w2022 ON g.store_number = w2022.store_number AND w2022.year = 2022
WHERE w2023.annual_whiskey_spend IS NOT NULL
ORDER BY call_priority_rank
LIMIT 30;
```

**How to read this output:**
- **`growth_2023_vs_2022`** → Is this store buying more whiskey over time, or less? A positive number means they're on an upswing. A negative number means they're pulling back — maybe a bad sign, or maybe they're switching suppliers.
- **`growth_2022_vs_2021`** → Two years of growth context. If both are positive, the trend is consistent. If 2022 was up and 2023 is down, something changed.
- **`priority_score`** → This is a simple combined score: spend × growth multiplier. It rewards stores that are both large AND growing. A store spending $80K with 20% growth scores higher than an $80K store with 0% growth.
- **`call_priority_rank`** → Hand this list to the sales team. Start at rank 1. Work down.
- **`LAG()` function** → This is a window function. It "looks back" one row within each `PARTITION BY store_number` group, ordered by year. That's how you calculate year-over-year change without a self-join.
- **`NULLIF(..., 0)`** → Prevents division by zero when a store had $0 spend in the prior year.

---

## Key SQL Patterns Reference

| Business Question | SQL Pattern | Query Used |
|---|---|---|
| Is the market growing? | Time-series `GROUP BY year` | 1A |
| Where is demand concentrated? | `GROUP BY location` + `RANK() OVER` | 1B |
| What does a typical store look like? | `NTILE(4)` distribution buckets | 1C |
| Who buys in our price range? | `HAVING avg_price BETWEEN x AND y` | 2A |
| Who hasn't bought from us? | Anti-join: `LEFT JOIN ... WHERE NULL` | 2B |
| Who is growing vs declining? | `LAG()` window function + YoY calc | 3 |
| Who should we call first? | Combined score + `RANK() OVER` | 3 |

---

## The Recommendation Format

When you present findings, use this structure:

1. **Finding** — What did the data actually say?  
   *"The Iowa whiskey market grew 14% in 2023. Most of that came from existing stores buying more, not new stores entering."*

2. **Implication** — What does that mean for the decision?  
   *"The opportunity is in stores already in the habit of buying whiskey — not in converting beer-only stores. Distribution, not education, is the play."*

3. **Action** — What happens Monday morning?  
   *"Prioritize the top 30 stores on the gap list ranked by growth trajectory. Start with Des Moines and Cedar Rapids — that's where the volume is and where your logistics are least expensive."*

---

*Dataset: `bigquery-public-data.iowa_liquor_sales.sales` — Updated regularly, free tier accessible via BigQuery sandbox.*
