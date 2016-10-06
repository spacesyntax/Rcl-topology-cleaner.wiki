The tool has two main purposes: check if a given layer are complies with the road network topology rules, and fix any problems based on those rules.  
* The first part means that we have a clear [definition of those rules][https://github.com/OpenDigitalWorks/Rcl-topology-validation/wiki/Geometry-and-topology-rules] and possible parameters/thresholds.  
* The result is a list of errors of different types, associated with the "offending" features.  
* The second part means that we have [geometric/topological algorithms][https://github.com/OpenDigitalWorks/Rcl-topology-validation/wiki/Geometry-and-topology-algorithms] to fix the problems.
* The result is a new layer with a clean road network topology that can be used in a range of analyses.  

The tool should work with any layer in QGIS with a projected CRS.  
It should make the most of speed ups available from specific file formats (i.e. geodatabases), especially for large data sets. This means using SQL in the database instead of QGIS layer operations. This can be implemented at a second stage, after the tool works with normal layers using QGIS API.

