# SIOP Hub

How much stock should each plant hold? This project works it out for 150 invented products in five plants.

![Inventory dashboard on synthetic data](docs/images/dashboard.png)

SIOP means sales, inventory and operations planning. **All data is synthetic** and created by [`src/data_generator.py`](src/data_generator.py) with a fixed seed.

## What it does

- Loads 24,000 daily stock records into a DuckDB star schema.
- Computes safety stock from changes in both demand and delivery time.
- Forecasts demand for 30 days with Holt's linear smoothing (no seasons).
- Groups products by value (ABC) and by how steady demand is (XYZ).
- Lets a planner move a slider and see the extra stock a late supplier would need.

Safety stock follows the standard formula: Z × √(L × σd² + d² × σL²). Here L is delivery time and d is daily demand.

## Run it

```bash
git clone https://github.com/rajmodi262/siop-inventory-optimization-hub.git
cd siop-inventory-optimization-hub
pip install -r requirements.txt
PYTHONPATH=. python src/etl_pipeline.py
streamlit run app.py
```

Tests: `PYTHONPATH=. pytest tests` (8 tests).

## Data model

```mermaid
erDiagram
  dim_plant ||--o{ dim_siop_plan : has
  dim_product_sku ||--o{ dim_siop_plan : has
  dim_date ||--o{ fact_inventory_daily_snapshot : has
  dim_plant ||--o{ fact_inventory_daily_snapshot : has
  dim_product_sku ||--o{ fact_inventory_daily_snapshot : has
  dim_supplier ||--o{ fact_inventory_daily_snapshot : has
  dim_plant {
    varchar plant_id
    varchar plant_name
    varchar region
    varchar country
    varchar city
    varchar manufacturing_focus
    numeric operating_capacity_pct
  }
  dim_product_sku {
    varchar sku_id
    varchar sku_name
    varchar product_category
    varchar product_subfamily
    varchar abc_classification
    varchar xyz_demand_variability
    varchar unit_of_measure
  }
  dim_supplier {
    varchar supplier_id
    varchar supplier_name
    varchar tier_level
    varchar country
    int avg_contracted_lead_time_days
    numeric lead_time_std_dev_days
    numeric historical_otif_pct
  }
  dim_date {
    int date_key
    date full_date
    int year
    varchar quarter
    int month
    varchar month_name
    int week_of_year
  }
  dim_siop_plan {
    varchar plan_id
    varchar plant_id
    varchar sku_id
    date plan_month
    int unconstrained_forecast_qty
    int constrained_production_plan_qty
    numeric committed_capacity_hours
  }
  fact_inventory_daily_snapshot {
    bigint snapshot_id
    int date_key
    varchar plant_id
    varchar sku_id
    varchar supplier_id
    int on_hand_qty
    int in_transit_qty
  }
```

## Limits

- On this data a plain average beats the forecast: 30% average error against 38% over a 15-day test.
- The safety stock tab uses one fixed delivery spread of 3 days, so it shows a difference even before a slider is moved. That difference is not a saving.
- The forecast tab joins the plants of a product into one time line, which makes the chart jump.
- Use pandas 2 (`pip install "pandas<3"`). The forecast uses a call that pandas 3 removed.
- The invented data is not realistic yet. It marks about 91% of stock value as slow-moving, which no real plant would accept.
- Any saving shown in the app is simulated. It is not a business result.
- Two checks guard the load: references between tables, and stock rules such as no negative stock.
- The pictures in `powerbi/mockups` are design drawings, not a working Power BI report.
