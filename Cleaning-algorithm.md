The cleaning algorithms performs the following processes in the specified order:

## 0. Snap

Geometries of the input layer are translated in well-known-representation strings and the number of decimals of coordinates are cut off at the x decimal precision if specified by the user.

## 1. Geometry cleaning
Invalid and point geometries are removed. Multipart geometries are broken into their single part compinents. 

## 2. Topology cleaning
 * **2.1. Cleaning of duplicate features**
   If multiple features have the same geometry only one feature is kept. 

 * **2.2. Cleaning of isolated lines** 

 * **2.3. Breaking intersecting features**
The algorithm loops through every line in the network and checks where it intersects with other lines. Intersections can be: 

* points (shared vertices or vertex - endpoint) 
* multipoints 
* lines (overlapping features) 
* multilines (overlapping features)   

When features overlap, the overlapping section is cleaned by keeping only one feature.  This is similar to the  removal of duplicate features.

 * **2.4. Cleaning isolated lines** 

 * **2.5. Merging lines between intersections** 

 * **2.6. Cleaning of isolated lines** 


