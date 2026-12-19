# SIOP Hub

How much stock should each plant hold? This project works it out for 150 invented products in five plants.

![Inventory dashboard on synthetic data](docs/images/dashboard.png)

SIOP means sales, inventory and operations planning. **All data is synthetic** and created by [`src/data_generator.py`](src/data_generator.py) with a fixed seed.

## What it does

- Loads 24,000 daily stock records into a DuckDB star schema.
- Computes safety stock from changes in both demand and delivery time.
- Forecasts demand for 30 days with Holt-Winters smoothing.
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

## Limits

- The invented data is not realistic yet. It marks about 91% of stock value as slow-moving, which no real plant would accept.
- Any saving shown in the app is simulated. It is not a business result.
- Two checks guard the load: references between tables, and stock rules such as no negative stock.
- The pictures in `powerbi/mockups` are design drawings, not a working Power BI report.
