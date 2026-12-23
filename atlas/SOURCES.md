# Offline atlas

The game draws flights and airport markers over three bundled maps. [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) publishes the source layers for these files as public domain data. Tom Patterson, Nathaniel Vaughn Kelso and the Natural Earth contributors created the source maps. The separate OpenStreetMap layer has [its own license and attribution](https://www.openstreetmap.org/copyright).

## Geography

The atlas uses WGS 84 geographic coordinates. The regional maps cover 144° W to 56° W and 20° N to 60° N, with their upper left corner at (−144, 60). The globe wraps the full −180° to 180° longitude range.

| File | Pixels | Projection and normalized coordinates |
| --- | --- | --- |
| `world.webp` | 5,400 × 2,700 | Equirectangular. `x = (longitude + 180) / 360` and `y = (90 − latitude) / 180` |
| `terrain.webp` | 5,280 × 3,200 | Regional detail on the globe. `x = (longitude + 144) / 88` and `y = (60 − latitude) / 40` |
| `mercator.webp` | 5,280 × 3,302 | Regional Web Mercator. Same x as terrain, with `y = (M(60°) − M(latitude)) / (M(60°) − M(20°))` where `M(φ) = asinh(tan(φ))` |

We resampled the relief and land cover at the same coordinates. Combining three levels of relief and using land cover to interpolate between sand and sage tones keeps the airline overlay legible. Vector polygons mask oceans and lakes. Shorelines brighten toward land. Three depth contours shade offshore waters. Administrative boundaries and rivers are rendered separately over the terrain.

The map gives geographic context. It depicts modern boundaries and idealized land cover. It does not establish airport opening dates, regulatory rights or market sizes in the game.

## Data

The layers below come from Natural Earth's 1:10 million series. Versions match the metadata in the downloaded archives. The date of retrieval was December 22, 2026.

| Source | Layer | Version |
| --- | --- | --- |
| [Shaded relief](https://www.naturalearthdata.com/downloads/10m-raster-data/10m-shaded-relief/) | [SR_HR](https://naturalearth.s3.amazonaws.com/10m_raster/SR_HR.zip) | 2.0.0 |
| [Natural Earth II](https://www.naturalearthdata.com/downloads/10m-raster-data/10m-natural-earth-2/) | [NE2_HR_LC](https://naturalearth.s3.amazonaws.com/10m_raster/NE2_HR_LC.zip) | 2.0.0 |
| [Physical geography](https://www.naturalearthdata.com/downloads/10m-physical-vectors/) | [Ocean](https://naturalearth.s3.amazonaws.com/10m_physical/ne_10m_ocean.zip) | 5.1.1 |
| Physical geography | [Lakes](https://naturalearth.s3.amazonaws.com/10m_physical/ne_10m_lakes.zip) and [ranked rivers](https://naturalearth.s3.amazonaws.com/10m_physical/ne_10m_rivers_lake_centerlines_scale_rank.zip) | 5.0.0 |
| Physical geography | Depth contours at [200 m](https://naturalearth.s3.amazonaws.com/10m_physical/ne_10m_bathymetry_K_200.zip), [1,000 m](https://naturalearth.s3.amazonaws.com/10m_physical/ne_10m_bathymetry_J_1000.zip) and [2,000 m](https://naturalearth.s3.amazonaws.com/10m_physical/ne_10m_bathymetry_I_2000.zip) | 4.1.0 |
| [Boundaries](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/) | [Countries](https://naturalearth.s3.amazonaws.com/10m_cultural/ne_10m_admin_0_boundary_lines_land.zip) and [states and provinces](https://naturalearth.s3.amazonaws.com/10m_cultural/ne_10m_admin_1_states_provinces_lines.zip) | 5.1.0 |

The optional `tools/atlas.cpp` utility contains the cartography settings and rebuild instructions. The game can render the atlas offline from the three bundled files.
