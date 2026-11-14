# atmos-satellite

Measured cloud-top temperatures over India for [AtmosIQ](https://github.com/gowthamgta/Atmos)'s 3D clouds, served by GitHub Pages at
https://gowthamgta.github.io/atmos-satellite/:

- `bt-h9/index.json`: Himawari-9 AHI, 10.4 and 3.9 um, parallax-corrected, empty where the satellite sees too slantwise (NOAA open data on AWS)
- `rgb-h9/index.json`: our own pictures from Himawari-9's raw bands on a 1 km Web Mercator grid over 75-97.5 E, 5-30 N (WebP with
  transparency): true colour, sandwich, convection, night microphysics; and a data pack (PNG, 2 km: red 10.4 um, green 6.2 um, blue 7.3 um,
  kelvin = 180 + value x 140/255)
- `bt/index.json`: Meteosat SEVIRI (Indian Ocean service), 10.8 and 3.9 um (EUMETSAT Data Store)
- `amv/index.json`: Atmospheric Motion Vectors (AMVs) from our Dual-Satellite Nowcast system (Meteosat-9 + Himawari-9), with TV-L1 optical flow QC, GFS temperature profile height assignment, and optimal viewing zenith angle fusion (<= 60°) on the forecast box [2-20°N, 70-99°E].

Each frame is a PNG on a 0.03 degree grid over 68-97.5 E, 5-37.5 N: red = 10.8 (10.4) um, green = 3.9 um, kelvin = offsetK + value x stepK
(0 = no data). The last hour is kept. AMV frames are compact GeoJSON FeatureCollections.

The code lives in Atmos (`pipeline/satellite_restore.py`, `satellite_bt.py`, `himawari_bt.py`, `himawari_rgb.py`, `amv_nowcast.py`); the workflow here runs it every 10 minutes
(started by cron-job.org) and deploys the result with Pages, so nothing piles up in this repository's history.

Data: Himawari-9 © JMA (via NOAA Open Data Dissemination); Meteosat © EUMETSAT.
