The cleaning algorithms performs the following processes in the specified order:

# 0.Snap

Geometries of the input layer are translated in well-known-represenation strings and the number of decimals of coordinates are cut off at the x decimal precision when specified by the user.

1. Geometry errors are removed (invalid, point geometries) or become single part geometries (multipart geometries) using methods from QGIS API. A multipart geometry is broken into its single part geometry components. 

2. Duplicate geometries are removed. 

3. Identify intersecting features.

at points 
self intersections

multipoints

lines

multilines 

isolated lines 

4. merge 

5. isolated lines  


