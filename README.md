<p align="center"><img src="docs/images/banner.jpg" alt="Global rainfall maps banner" width="100%"></p>

# Global rainfall maps from NASA GPM IMERG

Reads NASA GPM IMERG half-hourly satellite precipitation files (HDF5) and builds average rainfall maps for the same UTC hour across five days, 1 to 5 December 2017.

<p align="center"><img src="docs/images/how-it-works.png" alt="How Global rainfall maps works" width="100%"></p>

## Data

<p align="center"><img src="docs/images/results.png" alt="Global rainfall maps results" width="100%"></p>

Five IMERG V06B half-hourly files (`3B-HHR.MS.MRG.3IMERG.201712dd-S000000-...HDF5`) are included. Each holds calibrated precipitation in mm/hr on a 0.1° global grid (3,600 × 1,800 cells). Fill values below zero are masked before averaging.

## What is in this repository

| File | Purpose |
| --- | --- |
| `Rainfall_Precipitation_Map.ipynb` | Reads the HDF5 groups, extracts `precipitationCal`, averages the five days and draws the maps with Basemap |
| `*.HDF5` | The five input files |

## Run it

```bash
pip install h5py numpy pandas matplotlib basemap
```

Set `folder_path` in the second cell to the folder holding the HDF5 files and run the notebook.

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)
