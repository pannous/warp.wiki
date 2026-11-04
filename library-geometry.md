# Geometry

Points and vectors as number lists, polygons as lists of [x, y], geographic [lat, lon]: vector math (vec_...), polygon area and centroid, point in polygon, segment intersection, convex hull, haversine distance and bearing.

```warp
use geometry
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
polygon_area([[0, 0], [4, 0], [4, 3], [0, 3]])
```
→ `12`

```warp
point_in_polygon([2, 1], [[0, 0], [4, 0], [4, 3], [0, 3]])
```
→ `yes`

```warp
convex_hull([[0, 0], [2, 1], [4, 0], [2, 3], [1, 1]])
```
→ `[[0, 0], [4, 0], [2, 3]]`

```warp
round_to(haversine_km([52.52, 13.405], [48.137, 11.575]), 1)
```
→ `504.3`

```warp
segment_intersection([0, 0], [4, 4], [0, 4], [4, 0])
```
→ `[2, 2]`

Source: [lib/geometry.warp](https://github.com/pannous/warp/blob/main/lib/geometry.warp). Back to the [[library reference|library-reference]].
