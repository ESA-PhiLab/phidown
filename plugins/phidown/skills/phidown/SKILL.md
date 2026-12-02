---
name: phidown
description: Search, filter, couple, visualize, and download Copernicus Data Space, PhiSat-2, and AIS maritime data with the phidown project. Use this skill when a user asks to find Sentinel/Landsat/CCM/PhiSat-2 products, query by AOI/date/product type, couple or co-match products across sensors, levels, or providers, pair any EO product with AIS vessel tracks, draw interactive AOIs or plot footprint QA maps, run burst coverage analysis or merge-bursts, download by product name or S3 path, configure credentials (.s5cfg), or troubleshoot phidown CLI/Python workflows.
---

# Phidown

## Overview
Use this skill to run reliable Earth Observation search, product coupling, AIS maritime matching, footprint visualization, and download workflows with `phidown`.
Prefer deterministic commands, validate inputs and optional extras early, and return reproducible steps.

## Workflow

### 1. Confirm execution context
- Work from the phidown repo root (or an environment with `phidown` installed).
- Check core tooling before running downloads:
```bash
python --version
which s5cmd
python -m pip show phidown
```
- If `s5cmd` is missing for CDSE S3 downloads, stop and report the blocker.
- Check optional extras before running extended workflows:
  - **AIS integration:** `pip install "phidown[ais]"` (`shapely`, `pyarrow`, `huggingface-hub`)
  - **Visualization & interactive AOI:** `pip install "phidown[viz]"` (`folium`, `ipyleaflet`, `shapely`, etc.; add `phidown[jupyter_env]` for Jupyter widgets)
  - **Burst merging:** `pip install "phidown[sentinel1]"` (`numpy`, `tifffile`)

### 2. Choose operation mode
- **Direct CLI download:** `--name` when exact product name is known, `--s3path` when catalog lookup is unnecessary.
- **Quick CLI discovery:** `phidown list ...` for CDSE collections or `phidown list --provider phisat2 ...` for PhiSat-2 (INSULA).
- **Sentinel-1 burst workflows:** `phidown --burst-coverage ...` for AOI/date burst optimization; `phidown merge-bursts` to assemble downloaded burst SAFE/ZIP/JSON trees.
- **Multi-product coupling:** Couple any anchor product with one or more target collections, processing levels, or providers (e.g., S1+S2, PhiSat-2+S2, S1 SLC/GRD/RAW, S1/S2/S3 N-tuples) by footprint overlap and sensing-time delta. See `references/coupling.md`.
- **Generic EO + AIS maritime matching:** Extract any EO product's footprint WKT and padded UTC sensing window to query matching AIS vessel tracks via `download_ais_data` / `AISDataHandler`. See `references/ais.md`.
- **Interactive AOI & footprint QA visualization:** Draw AOIs in Jupyter with `create_polygon_tool` / `search_with_polygon`, or render standalone Folium HTML QA maps with `plot_product_footprints` / `plot_kml_coordinates`. See `references/visualization.md`.
- **Custom Python search:** Use `CopernicusDataSearcher` for advanced filtering, custom analysis, or notebook workflows.

### 3. Handle credentials safely
- Use `.s5cfg` for CDSE S3 downloads (`phidown` prompts on first download or `--reset`).
- For PhiSat-2 (`--provider phisat2` or `collection_name="PHISAT-2"`), ensure `.s5cfg` contains a `[phisat2]` section (or configure via `--reset`).
- Never print secrets, passwords, or tokens in output.

### 4. Execute with minimal, reproducible commands
- Download by name:
```bash
phidown --name "<PRODUCT_NAME>" -o "<OUTPUT_DIR>"
```
- Download by S3 path:
```bash
phidown --s3path "/eodata/..." -o "<OUTPUT_DIR>"
```
- List products over AOI/date (CDSE or PhiSat-2):
```bash
phidown list --collection "SENTINEL-1" --product-type "GRD" --bbox -5 40 5 45 --start-date "2024-01-01T00:00:00" --end-date "2024-01-31T23:59:59" --format "table"
phidown list --provider phisat2 --product-type "L1C" --bbox 10 45 12 46 --start-date "2025-01-01T00:00:00" --end-date "2025-03-31T23:59:59" --format "table"
```
- Burst coverage analysis & burst merging:
```bash
phidown --burst-coverage --bbox -5 40 5 45 --start-date "2024-08-02T00:00:00" --end-date "2024-08-15T23:59:59" --polarisation "VV" --format "json" --save "<OUTPUT_FILE>"
phidown merge-bursts "<BURST_DIR_OR_ZIP_OR_JSON>" --output-dir "<OUTPUT_DIR>"
```
- Python search (works for CDSE collections and `PHISAT-2`):
```python
from phidown.search import CopernicusDataSearcher

searcher = CopernicusDataSearcher()
searcher.query_by_filter(
    collection_name="SENTINEL-1",
    product_type="SLC",
    aoi_wkt="POLYGON((...))",
    start_date="2025-01-01T00:00:00",
    end_date="2025-01-31T23:59:59",
    top=100,
)
df = searcher.execute_query()
print(len(df))
print(df[["Name", "ContentDate"]].head(5))
```
- For full code templates on product coupling, generic EO + AIS matching, and interactive/Folium visualization, read the corresponding reference file below.

### 5. Verify outcome
- Confirm command exit status.
- For downloads, confirm expected files exist under output directory.
- For `merge-bursts`, inspect `manifest.safe`, `measurement/*.tiff`, and annotation XMLs; validate with the bundled `support/s1-level-1-product.xsd` when an XML validator is available.
- For list/analysis/coupling/AIS exports (`--save` or `.to_csv`), confirm output file exists and report row/pair/vessel counts.
- For Folium visualizations (`m.save(...)`), confirm the `.html` file exists and is non-empty.
- Report what was downloaded/listed/coupled/analyzed (or why no product matched).

## Guardrails
- Keep paths absolute when scripting automation.
- Validate S3 path starts with `/eodata/` before invoking S3 download.
- Validate AOI WKT is a valid polygon and date strings are ISO 8601 when building search queries.
- Normalize footprints from `GeoFootprint` (GeoJSON dict) with fallback to `Footprint` (`geography'SRID=4326;...'`) so coupling and AIS workflows work uniformly across CDSE and PhiSat-2.
- Prefer `phidown list ...` over `phidown --list ...` in new examples and user guidance.
- For `--burst-coverage`, require both `--start-date` and `--end-date`.
- Burst availability depends on the CDSE catalogue and may vary by acquisition date, area, platform, and acquisition mode.
- Only use `create_polygon_tool()` / `InteractivePolygonTool` in interactive Jupyter sessions; use `plot_product_footprints(...).save(...)` in scripts or headless environments.
- Prefer targeted tests over full suite when network-heavy tests are present.

## Troubleshooting
- For empty search results, relax filters one at a time: AOI -> date range -> product type -> attributes.
- For empty coupling results, widen `pad_hours` first, then lower `min_overlap_ratio` or relax cloud cover.
- For empty AIS results, widen `pad_minutes` (or split windows that cross UTC midnight) and inspect `AISDataHandler.get_errors()`.
- For empty burst results, verify the requested query against the CDSE catalogue, then relax orbit/subswath filters.
- For auth failures, refresh `.s5cfg` (or its `[phisat2]` section) using `--reset`.
- For download instability, retry with reduced scope (`--no-download-all` for S3 path mode).

## References
- CLI & Python command patterns: `references/commands.md`
- Generic multi-product coupling (cross-sensor, cross-provider, multi-level, N-tuples): `references/coupling.md`
- Generic EO product + AIS maritime integration: `references/ais.md`
- Interactive AOI selection & Folium footprint QA maps: `references/visualization.md`
