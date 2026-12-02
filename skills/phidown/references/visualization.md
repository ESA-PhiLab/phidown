# Interactive AOI Selection & Footprint Visualization

Use this workflow for interactive map-based AOI drawing in notebooks and Folium HTML footprint QA maps in both notebooks and scripts.

## Prerequisites
Install the visualization extra:
```bash
pip install "phidown[viz]"
```
For Jupyter interactive polygon widgets, also ensure `ipywidgets` and `shapely` are installed (`pip install "phidown[viz,jupyter_env]"`).

Verify availability before running:
```bash
python -c "import folium; from phidown.viz import plot_product_footprints"
```

## 1. Footprint QA Map (Scripts & Notebooks)

`plot_product_footprints()` renders an AOI polygon plus product footprints from any `phidown` search DataFrame (`GeoFootprint` or `Footprint` column) into an interactive Folium map and can be saved as standalone HTML.

```python
from phidown.viz import plot_product_footprints

m = plot_product_footprints(
    df,
    aoi_wkt=aoi_wkt,
    top_n=25,
    group_by="product",  # "swath", "burst", "product", or None
    zoom_start=8,
    add_layer_control=True,
)
m.save("./outputs/footprints_qa.html")
```

### Overlay AIS vessel points on the footprint map (optional)
```python
import folium

if not ais_df.empty:
    vessel_group = folium.FeatureGroup(name="AIS Vessels", show=True)
    for _, v in ais_df.iterrows():
        folium.CircleMarker(
            location=[float(v["lat"]), float(v["lon"])],
            radius=3,
            color="#d62728",
            fill=True,
            tooltip=f"{v.get('name', 'Unknown')} (MMSI: {v.get('mmsi', '')})",
        ).add_to(vessel_group)
    vessel_group.add_to(m)
    folium.LayerControl().add_to(m)
    m.save("./outputs/footprints_with_ais.html")
```

### Plot a KML footprint file
```python
from phidown.viz import plot_kml_coordinates

plot_kml_coordinates("path/to/map-overlay.kml", output_html="./outputs/kml_overlay.html")
```

## 2. Interactive Polygon Drawing Tool (Jupyter Notebooks Only)

Use `create_polygon_tool()` when working interactively in JupyterLab / Jupyter Notebook to draw AOIs and immediately extract WKT polygons.

```python
from phidown.interactive_tools import create_polygon_tool, search_with_polygon

# basemap_type: 'osm', 'satellite', 'topo', 'dark', 'terrain', 'night'
tool = create_polygon_tool(center=(45.0, 10.0), zoom=6, basemap_type="satellite")
tool.display()
```

After drawing one or more polygons in the notebook UI:
```python
# Extract WKT strings for any downstream search (CDSE, PhiSat-2, AIS, coupling)
wkt_list = tool.get_wkt_polygons()
aoi_wkt = wkt_list[0]

# Or run a direct search with the first drawn polygon
df = search_with_polygon(
    tool,
    collection_name="SENTINEL-2",
    product_type="S2MSI2A",
    start_date="2025-01-01T00:00:00",
    end_date="2025-01-31T23:59:59",
    cloud_cover_threshold=20,
    top=20,
)
```

## Guardrails
- Only use `create_polygon_tool()` / `InteractivePolygonTool` in interactive Jupyter sessions; for CLI or headless scripts, use `plot_product_footprints(...).save("...html")` instead.
- Always pass `top_n` (e.g. `25`-`50`) to `plot_product_footprints()` when DataFrames are large to keep HTML maps responsive.
- Confirm the output `.html` file exists and is non-empty after calling `m.save(...)`.
