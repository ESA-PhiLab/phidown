# Multi-Product Coupling Workflow

Use this workflow to couple any anchor Earth Observation product with one or more target collections or processing levels—across sensors, processing levels, or providers.

Common coupling patterns supported by `phidown`:
- **Cross-sensor optical + SAR:** Sentinel-1 (GRD/SLC) <-> Sentinel-2 (L1C/L2A)
- **Cross-provider:** PhiSat-2 (`collection_name="PHISAT-2"`, INSULA) <-> Sentinel-2 L1C/L2A or Sentinel-1 (CDSE)
- **Multi-level same-sensor:** Sentinel-1 SLC <-> GRD <-> RAW
- **Multi-sensor N-tuples (e.g. THOR/multimodal):** Anchor on one sensor (e.g. Sentinel-1 GRD) and match Sentinel-2 L2A + Sentinel-3 OLCI + Sentinel-3 SLSTR by minimum sensing-time span

## Prerequisites
- `shapely` for footprint geometry parsing and overlap calculations (`pip install "phidown[ais]"` or `pip install shapely`).
- If `PHISAT-2` is involved, `.s5cfg` must include a `[phisat2]` section (username/password for INSULA).

## Step 1: Normalize footprint and sensing window from any anchor row

Both CDSE and PhiSat-2 results expose `GeoFootprint` (GeoJSON dict) and `ContentDate` (`{"Start": ..., "End": ...}`). CDSE rows also expose `Footprint` (`geography'SRID=4326;POLYGON(...)'`).

```python
from datetime import timedelta
import pandas as pd
from shapely import wkt as shapely_wkt
from shapely.geometry import shape

def extract_footprint_geom(row):
    geo = row.get("GeoFootprint")
    if isinstance(geo, dict):
        return shape(geo)
    fp = row.get("Footprint")
    if isinstance(fp, str) and fp.strip():
        text = fp.split(";", 1)[1].rstrip("'") if fp.startswith("geography'") else fp
        return shapely_wkt.loads(text)
    raise ValueError(f"Row {row.get('Name')} has no GeoFootprint or Footprint.")

def extract_time_window(row, pad_hours: float = 24.0):
    cd = row["ContentDate"]
    start = pd.to_datetime(cd["Start"], utc=True)
    end = pd.to_datetime(cd.get("End", cd["Start"]), utc=True)
    delta = timedelta(hours=pad_hours)
    return (
        (start - delta).strftime("%Y-%m-%dT%H:%M:%S"),
        (end + delta).strftime("%Y-%m-%dT%H:%M:%S"),
        start,
    )
```

## Step 2: Query and rank coupled target products

Anchor on a DataFrame of primary products (`anchor_df`), query one or more target specifications (`targets`), compute spatial overlap ratio and sensing-time delta, and keep the best matches.

```python
from phidown.search import CopernicusDataSearcher

def couple_products(
    anchor_df: pd.DataFrame,
    target_collection: str,
    target_product_type: str | None = None,
    pad_hours: float = 24.0,
    min_overlap_ratio: float = 0.2,
    cloud_cover_threshold: float | None = None,
    top: int = 50,
    config_file: str = ".s5cfg",
) -> pd.DataFrame:
    rows = []
    for _, anchor in anchor_df.iterrows():
        anchor_geom = extract_footprint_geom(anchor)
        start_str, end_str, anchor_ts = extract_time_window(anchor, pad_hours=pad_hours)

        searcher = CopernicusDataSearcher()
        kwargs = dict(
            collection_name=target_collection,
            product_type=target_product_type,
            aoi_wkt=anchor_geom.wkt,
            start_date=start_str,
            end_date=end_str,
            top=top,
        )
        if cloud_cover_threshold is not None:
            kwargs["cloud_cover_threshold"] = cloud_cover_threshold
        if target_collection.upper() == "PHISAT-2":
            kwargs["config_file"] = config_file

        searcher.query_by_filter(**kwargs)
        cand_df = searcher.execute_query()
        if cand_df.empty:
            continue

        for _, cand in cand_df.iterrows():
            cand_geom = extract_footprint_geom(cand)
            inter_area = anchor_geom.intersection(cand_geom).area
            overlap = inter_area / anchor_geom.area if anchor_geom.area > 0 else 0.0
            if overlap < min_overlap_ratio:
                continue

            cand_ts = pd.to_datetime(cand["ContentDate"]["Start"], utc=True)
            dt_hours = abs((cand_ts - anchor_ts).total_seconds()) / 3600.0
            rows.append({
                "anchor_name": anchor["Name"],
                "anchor_start": anchor_ts.isoformat(),
                "target_name": cand["Name"],
                "target_start": cand_ts.isoformat(),
                "target_s3path": cand.get("S3Path"),
                "overlap_ratio": round(overlap, 4),
                "time_delta_hours": round(dt_hours, 3),
            })

    out = pd.DataFrame(rows)
    if not out.empty:
        out = out.sort_values(["anchor_name", "time_delta_hours", "overlap_ratio"], ascending=[True, True, False])
    return out
```

## Step 3: Multi-sensor N-tuple matching (3+ products)

To couple 3 or more sensors (for example S1 GRD + S2 L2A + S3 OLCI + S3 SLSTR):
1. Query each sensor independently over the shared AOI and date range.
2. Anchor on the sparsest or reference sensor (commonly Sentinel-1 or PhiSat-2).
3. For each anchor scene, pick the closest-in-time overlapping candidate from every other sensor within `max_delta_hours`.
4. Score each N-tuple by its total sensing-time span (`max(start_times) - min(start_times)`) and intersection area, then select the minimum-span tuple.

## Step 4: Export and guarded download

Always save the coupling table (e.g., CSV or GeoPackage) and verify pair counts/overlap before downloading:
```python
pairs_df.to_csv("./outputs/coupled_products.csv", index=False)
```
Download matched products with `searcher.download_product(name, output_dir=..., config_file=".s5cfg")` or `phidown --name "<PRODUCT_NAME>" -o "./data"`.
