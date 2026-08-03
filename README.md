# Dortmund 400m Walkability Service-Area Analysis

Network-based (not straight-line) 400m walkability analysis for Dortmund: for every one of 3,334 public transit stops and 365 grocery stores, the reachable footpath network within a 400m walk was computed using QGIS's Network Analysis toolbox, then merged into a single citywide coverage picture per amenity type.

**Live site:** https://eujoel1998-sudo.github.io/Dortmund-Walkability-Service-Areas/
**Interactive map:** [webmap/walkability_monitor.html](https://eujoel1998-sudo.github.io/Dortmund-Walkability-Service-Areas/webmap/walkability_monitor.html)

## Headline finding

| | Length | % of footpath network |
|---|---|---|
| Total footpath network | 2,832 km | 100% |
| Within 400m of a transit stop | 1,408 km | 49.7% |
| Within 400m of a grocery store | 440 km | 15.5% |

Every one of Dortmund's 12 Stadtbezirke shows a large gap between transit coverage and grocery coverage — even districts with above-average transit access (e.g. Scharnhorst, 55.4%) have some of the lowest grocery access (8.2%).

## Structure

```
index.html   Narrative page: methodology, citywide findings, per-district table
webmap/
  walkability_monitor.html   Interactive Leaflet monitor: toggle between transit
                             and grocery 400m coverage layers, district choropleth
                             by % of local footpath network covered
```

## Methodology

1. **Service area computation** (QGIS Network Analysis, "Service area (from layer)"): for every transit stop and every grocery store, the reachable footpath network within 400m walking distance was extracted as a separate feature.
2. **Union**: all per-point service areas for each amenity type were merged into one geometry (`GeoPandas.union_all()`), removing double-counted overlap between nearby origin points before measuring total covered length.
3. **District aggregation**: each Stadtbezirk's own footpath network length, transit-coverage length, and grocery-coverage length were computed via polygon intersection, so district % figures are directly comparable regardless of district size.
4. **Web rendering**: the merged coverage line geometries were buffered ~12m and simplified for legible, performant rendering as filled "coverage ribbons" in the webmap — the underlying computation is exact network distance, not a buffer.

## Source data

- `Working_docs/Portfolio/QGIS_Workshop/QGIS_Workshop/` — original QGIS project (`Dortmund_Serviceareaanalysis.qgz`) and all layers (`Allfiles/`)
- Transit stops: GTFS feed, NRW, April 2025 (`nrw-gtfs-04-2025/`)
- Footpath network, grocery POI: OpenStreetMap extract
- District boundaries: Stadt Dortmund Stadtbezirke (`Dortmund_BZK.shp` / `Statist_StadtbezirkePolygon.shp`)

## Regime cross-reference

Districts are also labelled with the same 5 city-sector regime scheme (Core/North/East/South/West City) used in the author's [Spatial Statistics Project](https://github.com/eujoel1998-sudo/Spatial-Statistics-Project) repo, for consistency across Dortmund-focused analyses.
