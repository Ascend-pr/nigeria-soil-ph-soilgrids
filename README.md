# nigeria-soil-ph-soilgrids
# Topsoil pH Across Nigeria: State and Zone Patterns from SoilGrids

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ascend-pr/nigeria-soil-ph-soilgrids/blob/main/Nigeria_Soil_pH_Analysis.ipynb)

**Question:** how does modelled topsoil pH (0–5 cm) vary across Nigeria's states and geopolitical zones?

**Answer in brief:** modelled pH is highest in the north-east and lowest in the south-south. The national pixel mean is 6.03 (median 6.1), and zone means fall from 6.37 in the North East to 5.20 in the South South.

![Modelled topsoil pH across Nigeria](figures/nigeria_soil_ph_map.png)

*White gaps are zero-valued pixels (excluded) and areas outside Nigeria.*

## Key results

| Zone | Mean pH | Pixels | States |
|---|---|---|---|
| North East | 6.369 | 4,464,650 | 6 |
| North West | 6.157 | 3,398,105 | 7 |
| North Central | 5.932 | 3,591,205 | 7 |
| South West | 5.864 | 1,187,332 | 6 |
| South East | 5.299 | 453,454 | 5 |
| South South | 5.198 | 1,256,251 | 6 |

- **National:** mean 6.031, median 6.1, middle 50% of pixels between 5.7 and 6.3 (14,350,997 non-zero pixels).
- **Highest state mean:** Borno (6.736). **Lowest:** Bayelsa (5.023).
- Zone means are pixel-count-weighted, so they equal the mean of all valid pixels in each zone.

These are summaries of **model predictions**, not field measurements.

## Data

| Dataset | Source | Notes |
|---|---|---|
| Soil pH in water, 0–5 cm, median prediction (`phh2o_0-5cm_Q0.5`) | [SoilGrids / ISRIC](https://dev-maps.isric.org/generated/soilgrids/phh2o.html) | 250 m grid, stored as pH × 10. CC BY 4.0 per the dataset metadata record. |
| National and state boundaries (37 admin-1 units) | [Nigeria COD-AB, HDX](https://data.humdata.org/dataset/cod-ab-nga) | OCHA. Check the HDX page for licence terms. |

## Method

1. Clip the SoilGrids raster (Interrupted Goode Homolosine projection) to Nigeria's national boundary.
2. Count zero-valued pixels separately and exclude them (see Limitations), then divide raw values by 10 to get pH units.
3. Rasterise each state polygon onto the grid and compute mean, median and pixel count per state.
4. Aggregate states into the six geopolitical zones, weighting by pixel count.

## Limitations

- **Zero-valued pixels.** 299,431 pixels (2.04% of valid pixels inside the national boundary) hold the value 0, and the GeoTIFF has no declared NoData value. They are excluded provisionally. In the diagnostic map they appear along river channels, around large water bodies, along the southern coast, and in compact patches. That pattern is consistent with non-soil surfaces, but it has not been checked against a land-cover layer, and the effect on individual state rankings has not been tested.
- **No field validation.** SoilGrids predictions were not compared with measured soil pH.
- **Averaging pH.** pH is logarithmic, so arithmetic means should be read with that in mind. Medians are reported alongside.

![Zero-valued pixels](figures/nigeria_zero_value_map.png)

## How to run

The notebook is written for **Google Colab** and reads its input from Google Drive.

1. Click the Colab badge above.
2. In your Google Drive, create a folder named `Nigeria_Soil_pH_Project` (directly in *My Drive*).
3. Put `nigeria_soil_ph.tif` in that folder. The raster is **not** included in this repository. It is the SoilGrids layer `phh2o_0-5cm_Q0.5` for Nigeria's extent, in the native Interrupted Goode Homolosine projection (the file used here is 5,410 × 4,284 pixels). Download instructions: [SoilGrids WCS documentation](https://docs.isric.org/globaldata/soilgrids/WCS_from_Python.html).
4. Run all cells. The boundary archive downloads automatically on the first run, and outputs are written to the same Drive folder.

Dependencies are listed in `requirements.txt`. Colab already includes most of them, and `geopandas` and `rasterio` may need installing there.

## Repository contents

```
Nigeria_Soil_pH_Analysis.ipynb   Executed notebook with saved outputs
figures/                         Charts and maps exported by the notebook
results/                         CSV exports: state, zone, national summary, raster quality
requirements.txt                 Python dependencies
```

## Attribution

Soil data: ISRIC – World Soil Information, SoilGrids (CC BY 4.0). Boundaries: OCHA / Humanitarian Data Exchange.

Author: [Ascend-pr](https://github.com/Ascend-pr)
