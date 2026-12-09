# Lidar terrain scout

Pick any area in the US on a map and explore it in 3D from USGS lidar elevation (3DEP)
with USGS NAIP aerial photos draped on it. Click points to measure drops, distances and
a true-scale elevation profile, and export a 3D-printable STL.

The Imagery panel flips through dated photos of the area: Esri World Imagery Wayback
(every version of Esri's map since 2014, with the day each photo was taken), NAIP by
year (2010 on) and Sentinel-2 (10 m, every few days since 2015, with a month filter).

Open it: https://bcheseb.github.io/lidar-scout/

Everything is fetched live by your browser from public services; nothing is stored here.
Elevation and the default photos are public-domain USGS data. Dated imagery: Esri World
Imagery Wayback (Esri, Vantor/Maxar and other providers; view with attribution), and NAIP
(USDA) and Sentinel-2 (ESA Copernicus) through Microsoft's Planetary Computer. Plain static page (three.js,
Leaflet and proj4 from CDNs).
