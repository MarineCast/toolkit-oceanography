# USGS wave inputs and coordinate provenance

**Deferred by the user — 2026-11-02.** The investigation and draft request below
are retained for possible later use. Current wave delivery work uses ERA5 and
SalishSeaCast. The draft is not authorized for sending; USGS work requires a
new request to resume.

Source investigation checked **2026-11-02**. This extends the
[regional Waves contract](WAVES_REGIONAL.md). It identifies upstream inputs and a
concrete missing coordinate companion; it does not qualify new USGS H3 values or
establish independent model accuracy.

## Author processing code

Kai Parker's public [PS-Cosmos repository](https://github.com/ParkerKai/PS-Cosmos)
was inspected at commit `5726d7b5d4baaa283a51e5560457af6ac114bd78`.
The complete main tree has 305 entries, one listed branch and no GitHub releases.
Nine relevant retained files were checked against Git blob SHA-1 and SHA-256
identities. No upstream code was executed or copied into the toolkit runtime;
public availability does not supply an assumed software license.

| Upstream input | Evidence and role |
| --- | --- |
| `LUT_output_<county>_ERA5/LUT_output_<county>_ERA5_10mIsobath.mat` | [ERA5 loader](https://github.com/ParkerKai/PS-Cosmos/blob/5726d7b5d4baaa283a51e5560457af6ac114bd78/Waves/Waves_CalcCDF_era5.py) reads `LUTout` fields including `Hs`, `Dm`, `Tm`, `t`, `lat`, `lon` and `depth`. Coordinate role/order must be checked against the actual data. |
| `LUT_output_KingPierce_ERA5_10mIso_1941_2023.mat` | [Station-order fix](https://github.com/ParkerKai/PS-Cosmos/blob/5726d7b5d4baaa283a51e5560457af6ac114bd78/Waves/Waves_CdfDiff_StationFix.py) explicitly reads `lat_10mIso/lon_10mIso` and `lat_ncPoint/lon_ncPoint` from this older combined-county file. |
| `LUT_output_SanJuan_ERA5_5mIsobath.mat` | [Plot/statistics exporter](https://github.com/ParkerKai/PS-Cosmos/blob/5726d7b5d4baaa283a51e5560457af6ac114bd78/Waves/Waves_shapefileOut.py) and validation code select this variant for San Juan. This is a qualification question, not proof that the released San Juan values use 5 m depth. |

The scripts reference mapped-drive inputs. The inspected main tree contains no
MATLAB inputs, model grids or coordinate lookup. The older combined King/Pierce
file cannot be substituted for newer county files without verified association.

The [release exporter](https://github.com/ParkerKai/PS-Cosmos/blob/5726d7b5d4baaa283a51e5560457af6ac114bd78/Waves/Waves_DataReleaseCombine.py)
uses the released filename pattern, packing scale `1e-4` and fill `-9999`.
It keeps incoming latitude/longitude fields, removes their time axis and deletes
the internal `DataSource` attribute. The coordinate warning is inherited. These
observations connect the code to the published schema; no release build manifest
proves that this exact commit produced the public files.

Station-fix code documents differing ERA5/CMIP6 station order. A valid lookup must
preserve **released county/file and native station index**, with original
coordinates available for verification. Sorting points or using CMIP6 array order
cannot establish that association.

## Bathymetry families identified in the referenced method

The [underlying wave-model publication](https://doi.org/10.1016/j.ocemod.2023.102231)
combines regional DEMs and GEBCO, prioritizes finer/newer data, then averages and
interpolates onto model grids. These source families and provider records were
identified; exact release-build tiles/checksums remain unverified.

| Source family | Native spacing | Provider record and qualification |
| --- | --- | --- |
| USGS CoNED Puget Sound TBDEM | 1 m | [2020 release, DOI P95N6CIT](https://www.usgs.gov/data/topobathymetric-model-puget-sound-washington-1887-2017): NAVD88/GEOID12B; NAD83(2011), UTM zone 10. Exact wave-build tiles unverified. |
| USGS CoNED Strait of Juan de Fuca TBDEM | 1 m | [DOI P9GB3PC8](https://doi.org/10.5066/P9GB3PC8): provider now advertises version 2, August 2026. It cannot automatically replace the original 2021 reference. |
| NOAA Strait of Juan de Fuca coastal DEM | 1/3 arc-second | [NCEI `dem:11514`](https://www.ncei.noaa.gov/metadata/geoportal/rest/metadata/item/gov.noaa.ngdc.mgg.dem%3A11514/html): NAVD88, WGS84. Exact build file/version unverified. |
| NOAA Port Townsend coastal DEM | 1/3 arc-second | [NCEI `dem:1786`](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.ngdc.mgg.dem%3A1786): provider documents NAVD88 and MHW variants; the model's variant must be confirmed. |
| NOAA British Columbia bathymetric DEM | 3 arc-second | [NCEI `dem:4956`](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.ngdc.mgg.dem%3A4956), published 2013: mixed contributing datums; provider permits assumed MSL with limitations. Model preprocessing unverified. |
| GEBCO global grid | 15 arc-second | [GEBCO](https://www.gebco.net/data-products/gridded-bathymetry): exact build release not established here. Local GEBCO 2026 is not a qualified replacement by filename or spacing alone. |

Reacquiring those DEMs alone leaves grid interpolation, datum handling, wet mask
and station selection unresolved. A small original coordinate extract can resolve
the spatial gate without a speculative regional reconstruction.

## Public-search and candidate checks

- Retained [P14VOPEY](https://doi.org/10.5066/P14VOPEY) inventory has 180 simulation
  NetCDF links and no MATLAB/coordinate companion. Hash-verified cached headers
  identify 2,990 station records across twelve baseline files. Their root names
  contain no effective-coordinate entry. Full recursive class inspection needs
  additional uncached metadata and was not completed.
- Related `PS-Cosmos-SFINCS` source contains code/placeholders, not a matching
  wave-coordinate payload. A local flood-model grid is not interchangeable with
  the regional wave-model output grid.
- A public `PugetSound150.mat` from Sean Crosby's older forecast repository was
  acquired and verified against its pinned Git blob. It contains `im`
  (1592 × 1138 × 3, uint8), `xim` and `yim`; plotting code calls it a basemap.
  It is an RGB image, **not bathymetry or a station lookup**. Its initial commit
  is November 2018 and it does not qualify the 2026 release.
- The indexed published-paper mirror currently returns HTTP 404 to a bounded
  direct request. Indexed method/reference excerpts and provider records were
  used; full live PDF/grid-table inspection was not completed.

Search scope is the named public repositories, release inventory and provider
records; absence there is not proof that a companion exists nowhere. No bulk DEM
or wave acquisition was initiated by this source investigation.

## Concrete remaining data request

A coordinate-only table for the 2,990 released station records should contain
released file/county, native station ID/index, original and effective model
latitude/longitude, model depth, CRS/datum and model-grid/source version. Duplicate
effective points and station-order qualifications must be retained. San Juan's
5 m/10 m variants require release-specific confirmation.

`Dm` still lacks an explicit incoming/FROM versus propagation convention, and
`Tm` lacks a spectral-moment definition in the exporter. The prepared request also
asks for those definitions and companion citation/redistribution conditions.
Older forecast code does not establish these definitions for the released data.

The draft addresses the official PCMSC release contact with a suggested copy to
Kai Parker's current published project address. **No message has been sent;
external contact requires explicit user authorization.**

Local evidence: `Reports/oceanography-usgs-wave-lineage-2026-11-02/` contains
`source-lineage.json`, Git identity checks, native object inventory, acquisition
receipt and `usgs-coordinate-request.txt`. External source text and the rejected
basemap stay in the configured work cache, not `Data/` or the toolkit runtime.
USGS publication stays gated. ERA5 and canonical bathymetry remain unchanged.
SSC separately passed its first-day 48-sample native check with 172 complete
daily height cells and began the existing backfill; this is not whole-history
completion or independent scientific certification.
