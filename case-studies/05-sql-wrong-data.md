# Case 05: SQL Query Returning Wrong or Duplicate Data

## Symptom
Customer reports their dashboard shows duplicate entries, or numbers/totals that don't match what they expect (e.g., "my order count shows double what it should be").

## Possible Causes
- A JOIN in the underlying query is producing duplicate rows (classic one-to-many join issue)
- Missing `WHERE` filter causing soft-deleted or old records to be included
- Timezone mismatch causing date-range queries to include/exclude wrong records
- Data genuinely duplicated at the source (e.g., a sync job ran twice)
- Aggregation (SUM/COUNT) applied incorrectly, e.g., before a JOIN instead of after

## Diagnostic Steps
1. **Reproduce with the customer's exact filters** (date range, account ID) in a read-only query environment.
2. **Check the raw data directly** with a simple query first, before assuming the dashboard logic is wrong:
   ```sql
   SELECT order_id, COUNT(*) 
   FROM orders 
   WHERE customer_id = 12345 
   GROUP BY order_id 
   HAVING COUNT(*) > 1;
   ```
   This immediately tells me if duplicates exist at the data level or only in the displayed report.
3. **If duplicates exist in raw data** — check if a JOIN elsewhere is multiplying rows:
   ```sql
   SELECT o.order_id, o.customer_id, oi.item_id
   FROM orders o
   JOIN order_items oi ON o.order_id = oi.order_id
   WHERE o.customer_id = 12345;
   ```
   If an order has 3 items, a naive `COUNT(o.order_id)` on this joined result will show 3 instead of 1 — this is one of the most common causes of "duplicate" complaints.
4. **Check for soft-deleted records** — is there an `is_deleted` or `status` column that isn't being filtered?
5. **Check timezone handling** — is the date filter comparing UTC timestamps against a local-time expectation?

## Root Cause (example scenario)
The dashboard's order count query joins the `orders` table with `order_items` to also show item-level details, but the COUNT is applied after the join — so orders with multiple items get counted once per item instead of once per order.

## Fix
- Correct query approach: count distinct order IDs, or aggregate item data separately before joining:
  ```sql
  SELECT COUNT(DISTINCT o.order_id) 
  FROM orders o
  JOIN order_items oi ON o.order_id = oi.order_id
  WHERE o.customer_id = 12345;
  ```
- As support: I'd verify this is indeed the cause using the raw queries above, document it clearly with example data, and escalate to engineering with the exact reproduction steps — this saves them significant investigation time.

## Customer-Facing Explanation
> "I looked into this and found the issue — your order count was being calculated in a way that counted orders with multiple items more than once. I've confirmed your actual order count is [correct number]. I've flagged this to our engineering team to fix the underlying calculation so the dashboard reflects this correctly going forward."
