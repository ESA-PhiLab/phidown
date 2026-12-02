# Phidown Command Patterns

## CLI quick checks
```bash
phidown --help
phidown --version
```

## Download by exact product name
```bash
phidown --name "S1A_IW_GRDH_1SDV_20141031T161924_20141031T161949_003076_003856_634E.SAFE" -o "./data"
```

## Download by S3 path
```bash
phidown --s3path "/eodata/Sentinel-1/SAR/IW_GRDH_1S/2024/05/03/..." -o "./data"
```

## Reset credential config
```bash
phidown --name "<PRODUCT_NAME>" -o "./data" --reset
```

## List CDSE products over AOI and dates
```bash
phidown list --collection "SENTINEL-1" --product-type "GRD" --bbox -5 40 5 45 --start-date "2024-01-01T00:00:00" --end-date "2024-01-31T23:59:59" --format "csv" --save "./outputs/products.csv"
```

## List PhiSat-2 products (INSULA provider)
```bash
phidown list --provider phisat2 --product-type "L1C" --bbox 10 45 12 46 --start-date "2025-01-01T00:00:00" --end-date "2025-03-31T23:59:59" --format "table"
```

PhiSat-2 requires a `[phisat2]` section in `.s5cfg` (or `--reset` to configure it interactively).

## Burst coverage analysis over AOI and dates
```bash
phidown --burst-coverage --aoi-wkt "POLYGON((10 45, 12 45, 12 46, 10 46, 10 45))" --start-date "2024-08-02T00:00:00" --end-date "2024-08-20T23:59:59" --polarisation "VV" --orbit-direction "DESCENDING" --preferred-subswath "IW1,IW2,IW3" --format "json" --save "./outputs/burst_coverage.json"
```

## Merge downloaded Sentinel-1 burst products
```bash
# Accepts burst SAFE directories, a collection directory, downloaded ZIPs,
# or the extractor's JSON tree.
phidown merge-bursts ./bursts --output-dir ./assembled
phidown merge-bursts ./downloads/burst_*.zip --output-dir ./assembled
phidown merge-bursts ./slc_tree.json --output-dir ./assembled --overwrite
```

The assembler writes one standard SAFE from compatible bursts. It requires
`numpy` and `tifffile`; install them with `pip install "phidown[sentinel1]"`.

## Python search and inspect (CDSE or PhiSat-2)
```python
from phidown.search import CopernicusDataSearcher

searcher = CopernicusDataSearcher()
searcher.query_by_filter(
    collection_name="SENTINEL-2",  # or "SENTINEL-1", "SENTINEL-3", "LANDSAT-8", "PHISAT-2"
    product_type="S2MSI2A",
    cloud_cover_threshold=20,
    aoi_wkt="POLYGON((10 45, 12 45, 12 46, 10 46, 10 45))",
    start_date="2025-01-01T00:00:00",
    end_date="2025-01-31T23:59:59",
    top=50,
)

df = searcher.execute_query()
print(f"results={len(df)}")
print(df[["Name", "ContentDate"]].head(10))
```

## Python burst mode search
```python
from phidown.search import CopernicusDataSearcher

searcher = CopernicusDataSearcher()
searcher.query_by_filter(
    burst_mode=True,
    swath_identifier="IW2",
    polarisation_channels="VV",
    orbit_direction="DESCENDING",
    start_date="2025-01-01T00:00:00",
    end_date="2025-01-15T00:00:00",
    top=20,
    count=True,
)

df = searcher.execute_query()
print(f"bursts={len(df)} total={searcher.num_results}")
```
