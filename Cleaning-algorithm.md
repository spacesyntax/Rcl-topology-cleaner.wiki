The cleaning algorithms performs the following processes in the specified order:

## 0. Snap

Geometries of the input layer are translated in well-known-representation strings and the number of decimals of coordinates are cut off at the x decimal precision if specified by the user.

## 1. Geometry cleaning
Invalid and point geometries are removed. Multipart geometries are broken into their single part compinents. 

## 2. Topology cleaning
 * **2.1. Cleaning of duplicate features**
   If multiple features have the same geometry only one feature is kept. 

 * **2.2. Breaking intersecting features**
The algorithm loops through every line in the network and checks where it intersects with other lines. Intersections can be: 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;points (shared vertices or vertex - endpoint including self intersections) 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;multipoints 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lines (overlapping features) 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;multilines (overlapping features)   

 * **2.3. Cleaning isolated lines** 

 * **2.4. Merging lines between intersections** 

 * **2.5. Cleaning of isolated lines** 


