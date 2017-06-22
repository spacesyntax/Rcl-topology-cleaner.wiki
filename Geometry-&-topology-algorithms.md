Geometry:

1. Clean invalid geometries using simple features tool from QGIS API (or PostGIS if relevant)
2. Break geometries into single parts

Topology:

1. Remove duplicates
2. Snap line end nodes that don't touch, within threshold
3. Merge two lines that touch only one another (no crossing)
4. Break lines that intersect at vertices
5. Break lines that intersect at a vertex the end nodes of other lines
6. Remove overlapping segments (could be result from steps 4 and 5, some can become duplicates)
7. Remove orphans
8. Identify connected components