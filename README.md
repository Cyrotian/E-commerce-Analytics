# E-commerce Analytics

A dbt project that models Olist-style Brazilian e-commerce data (orders, customers, products, payments, sellers, geolocation) plus a Walmart Trustpilot reviews dataset, on Postgres. It is a learning sandbox for core dbt patterns: seeds, staging views, ephemeral intermediate models, an incremental fact table, a snapshot, generic and singular tests, macros, and Jinja.

The dbt project itself lives in [`mini_shop/`](mini_shop/). Every dbt command below runs from that directory.

## Tech stack

| | |
|---|---|
| Transformation | [dbt Core](https://docs.getdbt.com/docs/introduction) (developed on 1.12) |
| Warehouse | PostgreSQL via `dbt-postgres` (developed on 1.11) |
| Source data | CSV seeds, committed to the repo |

The tests use the `data_tests:` key and `arguments:` block, so you need dbt 1.10 or newer.

## Data

All raw data ships as seeds in `mini_shop/seeds/`, so there is no external source to configure.

| Seed | ~Rows | Description |
|---|---:|---|
| `customers` | 99k | Customer IDs, unique IDs, and location |
| `orders` | 99k | Order status and lifecycle timestamps |
| `order_items` | 113k | Line items with price and freight |
| `payments` | 104k | Payment type, installments, and value |
| `products` | 33k | Product category and physical attributes |
| `sellers` | 3k | Seller location |
| `geolocation` | 1M | Zip-code prefix coordinates (59 MB, the largest seed) |
| `walmart_trustpilot_reviews` | 4k | Reviewer name, star rating, headline, and review text |

## Project layout

```
.
├── README.md
├── logs/                          dbt logs from `dbt init` (not part of the project)
└── mini_shop/                     dbt project root
    ├── dbt_project.yml
    ├── seeds/                     raw CSVs loaded with `dbt seed`
    ├── models/
    │   ├── staging/               stg_* views, 1:1 with each seed; schema.yml holds tests
    │   ├── intermediate/          int_* ephemeral models (joins, dedup)
    │   └── marts/                 fct_orders, mart_product_sales
    ├── snapshots/                 customers_check_scd
    ├── macros/                    calculate_discount, safe_divide (stub)
    ├── analyses/jinja/            Jinja practice queries (compiled, not materialized)
    └── tests/                     singular data tests
```

## Models

Materializations are set per folder in `dbt_project.yml` (staging = view, intermediate = ephemeral, marts = table). Individual models override these in their own `config()` block.

```mermaid
flowchart LR
    subgraph seeds
        s_customers[customers]
        s_orders[orders]
        s_items[order_items]
        s_products[products]
    end
    s_customers --> stg_customers
    s_orders --> stg_orders
    s_items --> stg_order_items
    s_products --> stg_products

    stg_orders --> int_customer_record_latest
    stg_customers --> int_customer_record_latest
    int_customer_record_latest --> customers_check_scd[[customers_check_scd<br/>snapshot]]

    stg_order_items --> int_order_items_enriched
    stg_products --> int_order_items_enriched
    int_order_items_enriched --> mart_product_sales

    stg_orders --> fct_orders
```

`stg_payments`, `stg_sellers`, `stg_geolocation`, and `stg_reviews` are staged but not yet used downstream.

### Staging (`models/staging/`, views)

One model per seed with column selection and light renaming (for example, `"product category"` becomes `product_category` in `stg_products`): `stg_customers`, `stg_orders`, `stg_order_items`, `stg_payments`, `stg_products`, `stg_sellers`, `stg_geolocation`, `stg_reviews`.

### Intermediate (`models/intermediate/`, ephemeral)

| Model | Purpose |
|---|---|
| `int_customer_record_latest` | Keeps one row per `customer_unique_id`, the one from their most recent order (`row_number()` over purchase timestamp). |
| `int_order_items_enriched` | Order items left-joined to `product_category`. |

Ephemeral models are inlined as CTEs, so they create nothing in the database.

### Marts (`models/marts/`)

| Model | Materialization | Purpose |
|---|---|---|
| `fct_orders` | incremental, `unique_key=order_id` | Orders from `stg_orders`. Incremental runs reprocess orders from the 7 days before the latest `order_purchase_timestamp` already in the table. |
| `mart_product_sales` | ephemeral | Items sold and total revenue per product category. |

### Snapshot (`snapshots/`)

`customers_check_scd` uses the `check` strategy on `int_customer_record_latest`, keyed on `customer_unique_id`, and watches `customer_zip_code_prefix`, `customer_city`, and `customer_state`. It is configured with `schema='snapshots'`, which dbt's default schema naming turns into `<target_schema>_snapshots`.

### Macros and Jinja practice

- `calculate_discount(price_column, discount_rate)` returns `price - (price * rate)`. It is used by `analyses/jinja/discount_macro.sql`.
- `safe_divide(numerator, denominator)` is a placeholder with no body yet.
- `analyses/jinja/` holds small queries for practicing Jinja: `{% set %}` variables, `{% if %}`, and `{% for %}` with `loop.last` (`include_cancelled`, `max_values`, `min_order_value`, `tax_rate`, `discount_macro`).

Analyses are compiled but never run. Compile one and read the SQL it produces:

```bash
dbt compile --select tax_rate
# output: mini_shop/target/compiled/mini_shop/analyses/jinja/tax_rate.sql
```

## Tests

10 tests in total.

- **Generic** (`models/staging/schema.yml`, 9 tests):
  - `stg_customers`: `customer_id` is `not_null` and `unique`; `customer_unique_id` is `not_null`.
  - `stg_orders`: `order_id` is `not_null` and `unique`; `customer_id` is `not_null` and has a `relationships` test to `stg_customers`; `order_status` is `not_null` and `accepted_values` (`created`, `approved`, `invoiced`, `processing`, `shipped`, `delivered`, `unavailable`, `canceled`).
- **Singular** (`tests/assert_non_negative_prices.sql`, 1 test): fails if any `stg_order_items.price` is negative.

## Getting started

### Prerequisites

- A recent Python 3 (development used 3.12)
- A running PostgreSQL instance with a database you can write to. Use **PostgreSQL 16 or newer**: `int_customer_record_latest` uses a subquery in `FROM` without an alias, which earlier versions reject.

### 1. Install dbt

```bash
python -m venv .venv
source .venv/bin/activate
pip install dbt-postgres
```

### 2. Configure the connection

dbt reads credentials from `~/.dbt/profiles.yml`, which is not tracked in this repo. Add a profile named `mini_shop`, matching the `profile:` key in `dbt_project.yml`. The values below are placeholders:

```yaml
mini_shop:
  target: dev
  outputs:
    dev:
      type: postgres
      host: localhost
      port: 5432
      user: <your_user>
      password: <your_password>
      dbname: <your_database>
      schema: <your_schema>
      threads: 4
```

Then confirm dbt can connect:

```bash
cd mini_shop
dbt debug
```

### 3. Build

```bash
dbt seed       # load the CSVs into Postgres (geolocation has ~1M rows, so expect this one to be slow)
dbt run        # build staging views and the fct_orders incremental model
dbt snapshot   # capture customer changes into customers_check_scd
dbt test       # run generic and singular tests
```

`dbt build` runs seeds, models, snapshots, and tests together in dependency order.

To skip the large geolocation seed, which nothing downstream uses yet, load the others by name:

```bash
dbt seed --select customers orders order_items payments products sellers walmart_trustpilot_reviews
```

If you do, `stg_geolocation` will fail on `dbt run`. Exclude it with `dbt run --exclude stg_geolocation`.

To browse the generated docs and lineage graph:

```bash
dbt docs generate && dbt docs serve
```

## Known gaps

Small issues that are fine for a sandbox but worth knowing before you build on the project.

- **`mart_product_sales` creates no table.** The `marts` folder default is `table`, but this model sets `materialized='ephemeral'`, so `dbt run` skips it as a database object. Change its `config()` to `table` or `view` if you want to query it.
- **`analyses/jinja/include_cancelled.sql` filters nothing.** It excludes `'cancelled'`, but the data (and the `accepted_values` test) spell it `'canceled'`. About 625 orders carry that status.
- **Empty placeholders:** `models/marts/_marts.yml` and `models/intermediate/error.sql` are empty files, and the `safe_divide` macro has no body. The marts have no tests or documentation yet.
- **`logs/`** at the repo root is committed. It comes from running `dbt init` one level above the project, so the project's own `.gitignore` does not cover it.

## Resources

- [dbt documentation](https://docs.getdbt.com/docs/introduction)
- [dbt Discourse](https://discourse.getdbt.com/)
- [dbt community Slack](https://community.getdbt.com/)
