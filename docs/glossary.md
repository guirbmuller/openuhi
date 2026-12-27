# Reading a heat map

**Land surface temperature (LST)** tells you how hot a roof, road or patch of ground was when a
[satellite passed overhead](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature).
The air you breathe can have a different temperature.

**Surface urban heat island (SUHI)** describes how much warmer an urban surface is than a
[cooler reference area](https://www.epa.gov/heatislands/learn-about-heat-islands).
OpenUHI uses vegetation or the cooler parts of the same image as the reference.

**Normalized Difference Vegetation Index (NDVI)** uses [light reflected by plants](https://www.usgs.gov/landsat-missions/landsat-normalized-difference-vegetation-index)
to estimate how green a place is. Higher values usually indicate denser, healthier vegetation.

**WorldCover** is a [land cover map from the European Space Agency](https://esa-worldcover.org/en).
It helps distinguish built-up areas from trees, water and other surfaces.

**Getis–Ord Gi\* (hotspot)** checks whether a hot block is surrounded by other hot blocks.
A [statistically significant cluster](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-statistics/h-how-hot-spot-analysis-getis-ord-gi-spatial-stati.htm)
can help a neighborhood decide where to investigate heat exposure first.

**Bounding box (bbox)** is the [rectangle](https://www.rfc-editor.org/rfc/rfc7946#section-5)
that limits the study area. Give its edges in order from west to south to east to north.

**Universal Transverse Mercator (UTM)** divides the world into
[map zones](https://www.usgs.gov/faqs/what-does-term-utm-mean-utm-better-or-more-accurate-latitudelongitude).
Using the local zone lets the project measure distances between blocks in meters.

See the [methodology](methodology.md) for the calculations and their limits.
