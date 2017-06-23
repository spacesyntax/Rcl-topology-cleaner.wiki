This is a short overview of the main interaction from a user's perspective. Prior to the analysis the user must specify the following:

1. Choose the input layer (can be any QGIS layer)
	
2. Choose to apply a decimal precision threshold to the coordinates of the geometries.*(optional)*

3. Select output type for the cleaned layer

* If memory the user can type in a new name. 
* If shapefile, the user needs to specify the location and name of the file. 
* If postGIS, the user needs to select the database, schema and name to store the results. 

4. Load errors layer as a memory layer *(optional)*
There is an option to create a memory unlinks layer where the lines of the input layer cross. However, unlinks should be verified by the user as RCL may represent differently unlinked lines. For example in [OpenStreetMap](https://www.openstreetmap.org) network data unlinked segments cross but do not intersect whereas in [OS Open Roads] data segments that are unlinked may share a vertex. 


1. In a first stage the user sets the rules of what to check. In this case it's road centre line with fixed rules, but still there might be options related to tolerances and dependent on the data source.
2. Then the tool runs the rules checking the validity of the input.
3. At the end produces a report that allows the user to see the errors, zoom to them, etc.
4. The user can at this stage fix something manually (there could be a button to mark something as fixed)
5. Click a button to fix automatically one or more selected problems.
6. Or click a button to fix everything.