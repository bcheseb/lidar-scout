# Lidar terrain scout

Pick any area in the US on a map and explore it in 3D from USGS lidar elevation (3DEP)
with USGS NAIP aerial photos draped on it. Click points to measure drops, distances and
a true-scale elevation profile, and export a 3D-printable STL.

The Imagery panel flips through dated photos of the area: Esri World Imagery Wayback
(every version of Esri's map since 2014, with the day each photo was taken), NAIP by
year (2004 on, plus NAPP 1996-2003 where it exists), Sentinel-2 (10 m, every few days since
2015, with a month filter) and old Forest Service aerial photos (film back to the 1930s) for
parts of the national forests in New Mexico, Arizona and Alaska.

Open it: https://bcheseb.github.io/lidar-scout/

Everything is fetched live by your browser from public services; nothing is stored here.
Elevation and the default photos are public-domain USGS data. Dated imagery: Esri World
Imagery Wayback (Esri, Vantor/Maxar and other providers; view with attribution); NAIP
(USDA) and Sentinel-2 (ESA Copernicus) through Microsoft's Planetary Computer; older NAIP
years, NAPP and US Forest Service aerials from USDA's imagery portal (imagery.geoplatform.gov). Plain static page (three.js,
Leaflet and proj4 from CDNs).
