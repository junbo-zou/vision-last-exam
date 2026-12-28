# Provenance and derivation

- Source: camera MC107, Hyytiälä, Finland (61.84769 N, 24.29496 E), doi:10.5281/zenodo.7500220, CC BY 4.0.
- Frames: 2018-05-19, 12:01 to 14:31 camera clock (UTC+2), every 30 minutes. `build_assets.py` rebuilds the PNG files.
- Solar time of image 1: 12:01:39 - 2 h + 24.29496 deg x 4 min/deg + 3.6 min (equation of time) = 11:42.
- Month: taken from the capture timestamp.

## Month: region, shadows and vegetation together

The prompt gives no place and no seasonal reference. The solver infers the region and approximate latitude from the scene (boreal pine
stand with bilberry and lingonberry understorey) and uses knowledge of how that vegetation develops through the year.

1. The solar declination on 19 May (about +19.7 deg) recurs around 24 July. The shadows rule out late August (about +12 to +9 deg) but
   leave mid/late May and late July.
2. Deciduous bilberry leafs out in May and is in full leaf by July, over evergreen lingonberry. In May the new foliage is still sparse and
   brown litter shows between the shrubs; by late July the canopy is closed and greener. The six images show the sparse state, which
   rules out late July.

Neither cue is enough alone. Together they point to May.

Seasonal check on the same camera (2018, five frames a day around noon, central understorey region, medians):

| Period | Green chromatic coordinate | Share of pixels with red > green |
| --- | --- | --- |
| 1-10 May | 0.371 | 0.80 |
| **19 May** | **0.390** | **0.55** |
| 21-31 May | 0.394 | 0.46 |
| 21-31 July | 0.401 | 0.37 |

Late August (0.388, 0.58) is as brown as 19 May, but its declination is excluded by the shadows.
The solver does not receive these reference values; the difference has to be judged from the images and knowledge of boreal phenology.
