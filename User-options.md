Prior to the analysis the user must specify the following:

**1.** Choose the **input** network layer (can be any QGIS layer)
	
**2.** Choose to apply a **decimal precision** threshold to **snap** the endpoints of geometries.*(optional)*

**3.** Select **output type** for the cleaned layer

  * If memory the user can type in a new name. 
  * If shapefile, the user needs to specify the location and name of the file. 
  * If postGIS, the user needs to select the database, schema and name to store the results. 

**4.** Load **errors layer** as a memory layer *(optional)*

**5.** Load **unlinks layer** as a memory layer *(optional)*

  There is an option to create a memory unlinks layer where the lines of the input layer cross. However, unlinks should be verified by the user as RCL may represent differently unlinked lines. For example in [OpenStreetMap](https://www.openstreetmap.org) network data unlinked segments cross but do not intersect whereas in [OS Open Roads](https://www.ordnancesurvey.co.uk/business-and-government/products/os-open-roads.html) data segments that are unlinked may share a vertex. 

6. Press **run**. Pressing **cancel** will close and terminate the Road network cleaner.

