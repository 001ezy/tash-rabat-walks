# Terrain and connecting road sources

- Road centreline: © OpenStreetMap contributors, ODbL 1.0, https://www.openstreetmap.org/copyright. Public map API extract https://api.openstreetmap.org/api/0.6/map?bbox=75.21,40.81,75.33,40.98. The M-085 and connecting mapped tertiary road graph was traversed from OSM node 345760586 on the Naryn–Torugart highway to the mapped road beside Tash-Rabat (OSM attraction way 353624535). Road geometry transformed into original project's GeoPDF WGS84 transverse Mercator coordinate system. The final crossing of the north survey boundary was adjusted approximately 1.2 m to meet the original project road edge at x=218,z=0. Road width, grade and surface design are illustrative and not a survey.
- Regional relief: Mapzen Terrain Tiles on AWS, https://registry.opendata.aws/terrain-tiles/ ; dataset source documentation: https://github.com/tilezen/joerd/blob/master/docs/data-sources.md ; attribution: https://github.com/tilezen/joerd/blob/master/docs/attribution.md. SRTM terrain data courtesy of the U.S. Geological Survey. Zoom 12 Terrarium PNG samples bilinearly resampled on a 50 m grid in the original local projected coordinates. Height relative to model datum 3110 m. Not geodetic field survey; no engineering accuracy warranty.
- Entrance project's position: illustrative placement by registration of its local turn point and local road direction to the actual highway junction. Its source input is un-georeferenced and its stated site elevations are inconsistent with the absolute SRTM elevations here. Detailed caravanserai model uses the project's own 407 elevation points; regional model is separate.

## Downloadable derived geographic data

- [Road data](road-data.json): projected road centreline and OSM way IDs, distributed under [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- [Terrain data](terrain-data.json): model-relative SRTM-derived elevation grid and road alignment, with attribution metadata. The route geometry in this data is distributed under ODbL 1.0; SRTM elevation attribution above is preserved. This notice does not change the ownership of original architectural designs.

The total integrated 3D itinerary includes local project approaches in addition to the 14.79 km mapped regional road. It is a visualization for discussion, not a certified route, engineering survey or construction plan.
