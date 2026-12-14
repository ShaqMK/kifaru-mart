# Kifaru Mart sample data

Sample data for **Data Engineering, Sketched: dbt** (Season 4). Kifaru Mart is a fictional Kenyan supermarket chain with stores in Nairobi, Nakuru, Eldoret and Mombasa, plus an online shop. Every store name, brand, customer and number in these files is made up.

The data covers till sales and online orders from **1 October to 7 December 2026**. Amounts are in Kenyan shillings, stored as cents, as the raw systems send them.

## Using it

1. Copy everything in `seeds/` into your project's `seeds/` folder.
2. Keep the `+schema: raw` setting from Episode 2 in `dbt_project.yml`.
3. Run `dbt seed`.

dbt creates one table per file:

| Track | Where the tables land |
|---|---|
| A, Snowflake | your schema plus `_raw`, for example `analytics.dbt_njeri_raw.pos_sales` |
| B, DuckDB | `main_raw.pos_sales`, inside `kifaru.duckdb` |

Episode 2 loads the first five files (stores, products, pos_sales, shop_orders, payments). The other three are used from Episode 6 onwards.

## The files

| File | Rows | Source in later episodes | What it is |
|---|---:|---|---|
| `stores.csv` | 7 | `pos.stores` | six stores plus `ONLINE`, the online shop |
| `products.csv` | 26 | `erp.products` | SKU, name, brand, pack size and category |
| `categories.csv` | 9 | `erp.categories` | category name and department |
| `prices.csv` | 26 | `erp.prices` | today's shelf price; one row per SKU |
| `pos_sales.csv` | 5,137 | `pos.sales` | one row per till line |
| `shop_orders.csv` | 391 | `shop.orders` | one row per online order |
| `shop_order_lines.csv` | 924 | `shop.order_lines` | one row per item in an online order |
| `payments.csv` | 2,574 | `payments.payments` | one payment per till receipt or online order |

### Columns

- **stores:** store_code, store_name, town, region, opened_on
- **products:** sku, product_name, brand, pack_size, category_id, category
- **categories:** category_id, category_name, department
- **prices:** sku, price_kes, updated_at
- **pos_sales:** sale_id, receipt_no, store_code, customer_id, sku, qty, amount_cents, sold_at, _loaded_at
- **shop_orders:** order_id, customer_id, store_code, ordered_at, status, amt_cents, delivery_fee_cents, _loaded_at
- **shop_order_lines:** line_id, order_id, sku, qty, amount_cents, _loaded_at
- **payments:** payment_id, channel (`till` or `online`), reference (the receipt_no or order_id), method (`mpesa`, `card`, `cash`, `voucher`), amount_cents, paid_at, _loaded_at

`_loaded_at` records when the nightly load brought each row in, at about 02:00 the next morning.

## Quirks kept on purpose

The episodes clean up or test for each of these:

| Quirk | Episode |
|---|---|
| `status` arrives as `Delivered`, `delivered` and `Delivered ` (trailing space) | 4: trim and lower-case |
| `delivery_fee_cents` is empty for click-and-collect orders | 4: coalesce to 0 |
| Every row is old, so `dbt freshness` errors | 4: the check doing its job |
| `customer_id` is empty for shoppers without a loyalty card (about 40% of till lines) | 6 and 11 |
| `MANDAZI-MIX-1KG` has no category yet | 6: the left join keeps it |
| Till `sale_id` and online `line_id` overlap; both include 10422 | 8: a surrogate key on channel + line_id |
| ELD-01 sold nothing on 2026-11-20 (a power cut) | 8: a date spine fills the gap |
| `UNGA-2KG` costs 189 until 14 Nov and 205 from 15 Nov | 10: snapshots |

The totals reconcile:
- Each order's `amt_cents` equals the sum of its lines.
- Each till payment equals its receipt's lines.
- Each online payment equals the order plus its delivery fee.
- Cancelled orders have no payment.

## The snapshot exercise (Episode 10)

`prices.csv` is the price list as it stood on 1 October. To watch a snapshot record a change:

1. Run `dbt snapshot`.
2. Replace `seeds/prices.csv` with `extras/prices_from_15_nov.csv`, renaming it to `prices.csv`.
3. Run `dbt seed --select prices`.
4. Run `dbt snapshot` again.

`UNGA-2KG` now has two rows: 189 until 15 Nov, then 205. Five other SKUs change price too.

## Regenerating

The files come from `scripts/make_kifaru_sample.py` in the series repo. It uses a fixed random seed, so rerunning it produces identical files.
