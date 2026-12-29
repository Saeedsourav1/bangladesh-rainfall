# Bangladesh Rainfall Analysis

A toolkit for exploring, aggregating, and mapping historical and near-real-time rainfall across Bangladesh’s 8 divisions and 64 districts.

**Main purpose**:  
Turn a multi-decade rainfall time series into clear, place-specific answers about *how much rain fell, where, and how it compared with normal* — and export the result as a **GeoTIFF** ready for GIS, analysis, or reporting.


The core dataset is a 10-day CHIRPS-based product (satellite + station) covering January 1981 through early December 2026. Each record contains:

| Field       | Meaning                                                                 |
|-------------|-------------------------------------------------------------------------|
| `rfh`       | Rainfall in the 10-day period (mm)                                      |
| `rfh_avg`   | Long-term average for the same period (mm)                              |
| `n_pixels`  | Area weight used for proper spatial averaging                           |
| `PCODE`     | Administrative code (e.g. `BD10` = Barisal, `BD3026` = Dhaka district)  |
| `adm_level` | 1 = division, 2 = district                                              |

Because the source data arrives in roughly 10-day blocks (1st–10th, 11th–20th, 21st–end of month), the notebook first converts these blocks into estimated **daily** values by evenly distributing the period total. This makes arbitrary date-range sums straightforward, while remaining transparent that the daily numbers are interpolations.

## Key derived quantities

- **`total_mm`** – summed rainfall over the chosen window  
- **`normal_mm`** – expected rainfall for the same window  
- **`pct_of_normal`** – `(total_mm / normal_mm) × 100`  
  - 100 = exactly normal  
  - >100 = wetter than average  
  - <100 = drier than average  

Spatial aggregation respects area size (`n_pixels`) so that a large district is not given the same weight as a small one when pieces of the same PCODE appear in the raw file.

## Typical outputs

1. **Tables** – total rainfall and % of normal for any start/end date, filtered by division or single district.  
2. **Choropleth maps** – monthly rainfall surfaces for a whole year, or custom period maps coloured by total millimetres or % of normal.  
3. **Export formats**  
   - GeoTIFF (≈1 km grid) for GIS or further raster analysis  
   - GeoPackage for vector workflows in QGIS / ArcGIS  
   - High-resolution map images (TIFF) for reports

## Administrative codes (quick reference)

| Division (level 1) | Example districts (level 2)                     |
|--------------------|-------------------------------------------------|
| BD10 Barisal       | Barguna, Bhola, Patuakhali …                    |
| BD20 Chittagong    | Cox’s Bazar, Comilla, Rangamati …               |
| BD30 Dhaka         | Dhaka, Gazipur, Tangail …                       |
| BD40 Khulna        | Khulna, Jessore, Satkhira …                     |
| BD45 Mymensingh    | Mymensingh, Jamalpur, Netrakona …               |
| BD50 Rajshahi      | Rajshahi, Bogra, Pabna …                        |
| BD55 Rangpur       | Rangpur, Dinajpur, Kurigram …                   |
| BD60 Sylhet        | Sylhet, Sunamganj, Habiganj …                   |

The full district list is included in the notebook.

## How to use

1. Download the entire repository folder, which contains the rainfall CSV and the two GeoJSON boundary files.  
2. Install the required dependencies (if not already installed):  
   `pip install pandas matplotlib geopandas ipywidgets rasterio`  
3. Open the notebook and run all cells.  
4. Modify the date range and administrative boundary according to your requirements.  
5. Use the interactive control panel (date pickers + division/district dropdowns) to generate tables, maps, or export files with a single click.

## Interpreting the numbers

- A value of **110% of normal** means the period received 10% more rain than the long-term average for those same calendar days.  
- Because the underlying data are 10-day aggregates, short extreme events (e.g., a single-day cloudburst) are smoothed. The daily series is therefore best used for seasonal or multi-week totals rather than day-by-day extremes.  
- Missing days inside a requested window are flagged so the user knows the total is partial.

## Data provenance

- **Rainfall**: World Food Programme CHIRPS-based sub-national series.  
- **Boundaries**: Simplified ADM1 / ADM2 geometries from the R package *bangladesh*.

---

**Repository purpose**: Turn a long, multi-decade rainfall time series into clear, place-specific answers about how much rain fell, where, and how it compared with what is normal — with the primary goal of exporting spatial rainfall maps as GeoTIFF for any required dates.
