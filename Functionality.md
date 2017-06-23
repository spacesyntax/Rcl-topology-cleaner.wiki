The main purpose of the tool is to check if a given layer complies with the road network topology rules, and fix any problems based on those rules. 

* The specification of the rules can be found [here](https://github.com/OpenDigitalWorks/Rcl-topology-validation/wiki/Geometry-&-topology-rules). 
* The identification of errors and the cleaning of those "offending" features are implemented with specific [geometric/topological algorithms](https://github.com/OpenDigitalWorks/Rcl-topology-validation/wiki/Geometry-and-topology-algorithms) that use the QGIS API.
* The result is a new layer with a clean road network topology that can be used in a range of analyses.  

The tool works with any layer in QGIS. It does not have any dependencies apart from built-in libraries in QGIS python version. 
