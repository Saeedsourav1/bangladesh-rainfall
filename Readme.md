# Bangladesh Rainfall Analysis

A toolkit for exploring, aggregating, and mapping historical and near-real-time rainfall across Bangladesh's 8 divisions and 64 districts.

## What this repository does

It answers three questions from the data:

- **How much rain fell?** Total millimetres over any date range
- **Where did it fall?** By division or district
- **Was it normal?** As a percentage of the long-term average

## Data

The core dataset is a 10-day CHIRPS-based product (satellite + station) covering January 1981 through early December 2026. Each record carries:

| Field       | Meaning                                                              |
|-------------|----------------------------------------------------------------------|
| `rfh`       | Rainfall in the 10-day period (mm)                                   |
| `rfh_avg`   | Long-term average for the same period (mm)                           |
| `n_pixels`  | Area weight used for spatial averaging                               |
| `PCODE`     | Administrative code (`BD10` = Barisal, `BD3026` = Dhaka district)    |
| `adm_level` | 1 = division, 2 = district                                           |

The source data arrives in roughly 10-day blocks (1st–10th, 11th–20th, 21st–end of month). The notebook first converts these blocks into estimated **daily** values by distributing each period total evenly across its days. This makes sums over any date range straightforward, but the daily numbers are interpolations, not observations.

## Key derived quantities

| Quantity        | Meaning                                 |
|-----------------|-----------------------------------------|
| `total_mm`      | Summed rainfall over the chosen window  |
| `normal_mm`     | Expected rainfall for the same window   |
| `pct_of_normal` | `(total_mm / normal_mm) × 100`          |

For `pct_of_normal`:

- **100** = exactly normal
- **Above 100** = wetter than average
- **Below 100** = drier than average

Spatial aggregation is weighted by area (`n_pixels`), so large and small pieces of the same `PCODE` in the raw file are not given equal weight.

## Typical outputs

1. **Tables:** total rainfall and % of normal for any start and end date, filtered by division or single district
2. **Choropleth maps:** monthly rainfall for a whole year, or custom-period maps coloured by total millimetres or % of normal
3. **Exports:**
   - GeoTIFF (≈1 km grid) for GIS or further raster analysis
   - GeoPackage for vector workflows in QGIS or ArcGIS
   - High-resolution map images (TIFF) for reports

## Administrative codes (quick reference)

| Division (level 1) | Example districts (level 2)     |
|--------------------|---------------------------------|
| BD10 Barisal       | Barguna, Bhola, Patuakhali      |
| BD20 Chittagong    | Cox's Bazar, Comilla, Rangamati |
| BD30 Dhaka         | Dhaka, Gazipur, Tangail         |
| BD40 Khulna        | Khulna, Jessore, Satkhira       |
| BD45 Mymensingh    | Mymensingh, Jamalpur, Netrakona |
| BD50 Rajshahi      | Rajshahi, Bogra, Pabna          |
| BD55 Rangpur       | Rangpur, Dinajpur, Kurigram     |
| BD60 Sylhet        | Sylhet, Sunamganj, Habiganj     |

The full district list is included in the notebook.

## How to use

1. Place the rainfall CSV and the two GeoJSON boundary files in the same folder.
2. Install the dependencies:

   ```bash
   pip install pandas matplotlib geopandas ipywidgets rasterio
   ```

3. Open the notebook and run all cells.
4. Use the control panel (date pickers and division/district dropdowns) to generate tables, maps, or export files.

## Interpreting the numbers

- **110% of normal** means the period received 10% more rain than the long-term average for the same calendar days.
- The underlying data are 10-day aggregates, so short extreme events (such as a single-day cloudburst) are smoothed out. Use the daily series for multi-week or seasonal totals, not day-by-day extremes.
- Missing days inside a requested window are flagged, so you know when a total is partial.

## Data provenance

- **Rainfall:** World Food Programme CHIRPS-based sub-national series
- **Boundaries:** simplified ADM1 / ADM2 geometries from the R package *bangladesh*

---

*Purpose: turn a multi-decade rainfall time series into clear, place-specific answers about how much rain fell, where, and how it compared with normal.*
