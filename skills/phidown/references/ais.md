# Generic EO Product + AIS Maritime Integration

Use this workflow to pair **any** Earth Observation product (Sentinel-1, Sentinel-2, Sentinel-3, PhiSat-2, Landsat-8, CCM, etc.) with matching AIS vessel tracking records over the product's footprint and sensing window.

## Prerequisites
Install the AIS extra:
```bash
pip install "phidown[ais]"
```
Verify availability before running:
```bash
python -c "import huggingface_hub, pyarrow, shapely; from phidown.ais import download_ais_data"
```

## Step 1: Select any EO product

Run any `CopernicusDataSearcher` query (CDSE or PhiSat-2) and pick a product row `prod`:
```python
from phidown.search import CopernicusDataSearcher

searcher = CopernicusDataSearcher()
searcher.query_by_filter(
    collection_name="SENTINEL-2",  # Works with SENTINEL-1, SENTINEL-2, SENTINEL-3, PHISAT-2, etc.
    product_type="S2MSI2A",
    aoi_wkt="POLYGON((4.21 51.37, 4.48 51.37, 4.51 51.29, 4.465 51.17, 4.25 51.17, 4.19 51.25, 4.21 51.37))",
    start_date="2025-08-28T00:00:00",
    end_date="2025-08-29T00:00:00",
    top=20,
)
df = searcher.execute_query()
prod = df.iloc[0]
```

## Step 2: Extract footprint WKT and padded UTC time window

Extract the spatial AOI and sensing time window generically from `GeoFootprint` or `Footprint` and `ContentDate`. Padding by 15-60 minutes is recommended because AIS broadcast intervals vary by vessel speed.

```python
from datetime import timedelta
import pandas as pd
from shapely import wkt as shapely_wkt
from shapely.geometry import shape
from phidown.ais import download_ais_data

def fetch_ais_for_product(
    prod: pd.Series,
    pad_minutes: int = 30,
    override_aoi_wkt: str | None = None,
    verbose: bool = True,
) -> pd.DataFrame:
    # 1. Resolve AOI WKT
    if override_aoi_wkt:
        aoi_wkt = override_aoi_wkt
    elif isinstance(prod.get("GeoFootprint"), dict):
        aoi_wkt = shape(prod["GeoFootprint"]).wkt
    elif isinstance(prod.get("Footprint"), str):
        fp = prod["Footprint"]
        aoi_wkt = fp.split(";", 1)[1].rstrip("'") if fp.startswith("geography'") else fp
    else:
        raise ValueError(f"Product {prod.get('Name')} has no GeoFootprint or Footprint.")

    # 2. Resolve padded UTC window
    cd = prod["ContentDate"]
    start_dt = pd.to_datetime(cd["Start"], utc=True) - timedelta(minutes=pad_minutes)
    end_dt = pd.to_datetime(cd.get("End", cd["Start"]), utc=True) + timedelta(minutes=pad_minutes)

    return download_ais_data(
        start_date=start_dt.strftime("%Y-%m-%d"),
        end_date=end_dt.strftime("%Y-%m-%d"),
        start_time=start_dt.strftime("%H:%M:%S"),
        end_time=end_dt.strftime("%H:%M:%S"),
        aoi_wkt=aoi_wkt,
        verbose=verbose,
    )

ais_df = fetch_ais_for_product(prod, pad_minutes=30)
print(f"AIS points={len(ais_df)}, unique vessels={ais_df['mmsi'].nunique() if not ais_df.empty else 0}")
```

## Step 3: Handle multi-day / midnight-crossing windows & errors

- If `start_dt` and `end_dt` cross UTC midnight (`start_dt.date() != end_dt.date()`), split into two `download_ais_data` calls (one per day) and concatenate, because `start_time`/`end_time` are applied as daily filters.
- Use `AISDataHandler` directly when you want to inspect non-fatal fetch/filter warnings via `handler.get_errors()`:
```python
from phidown.ais import AISDataHandler

handler = AISDataHandler(verbose=True)
ais_df = handler.get_ais_data(
    start_date="2025-08-28",
    start_time="09:30:00",
    end_time="11:30:00",
    aoi_wkt=aoi_wkt,
)
errors = handler.get_errors()
```

## Standardized AIS Output Columns
`download_ais_data` returns a DataFrame with standardized columns first:
`name`, `lat`, `lon`, `source_date`, `timestamp`, `mmsi`, followed by original dataset fields (`COG`, `SOG`, `HEADING`, `NAVSTAT`, `IMO`, `CALLSIGN`, `TYPE`, etc.).

## Verification & Export
- Confirm `ais_df` is non-empty; if empty, widen `pad_minutes` first, then verify the date exists in the Hugging Face AIS dataset (`Lore0123/AISPortal`).
- Save matched records for downstream analysis:
```python
ais_df.to_csv("./outputs/ais_matched.csv", index=False)
```
- To visualize vessel positions over the EO footprint, combine with `references/visualization.md` (`plot_product_footprints` + Folium `CircleMarker`).
