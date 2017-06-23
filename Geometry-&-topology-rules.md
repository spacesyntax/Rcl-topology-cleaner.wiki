The tool deal with errors in geometries of features and its topological relationships. 

## Geometry
--------------------------------------------------------------------------------------------------------------------------

1. Geometry must be **valid**. 

2. Must not have **points**

3. Geometry must be **single part**
- A multipart geometry is broken into its single part geometry components. 

## Topology
--------------------------------------------------------------------------------------------------------------------------

1. Must not have **duplicates features**
- If many features have the same geometry only one feature is kept. 

2. Must not have **overlapping features**
- Overlapping features are eliminated. The overlapping section between features is cleaned by keeping only one feature similarly to the removal of duplicate features. 

3. **End nodes** of lines at crossings **must touch**
- Lines must be split at vertices that intersect end nodes of other lines.
- Lines must be split at vertices that intersect vertices of other lines.
- Lines must be split where they intersect themselves.

4. Crossings must have more than two end nodes, or nodes become vertices **

Lines are merged between intersections, to create single links between junctions. A junction is regarded as a point where at least one endpoint of three or more lines intersect. This can affect in the output layer [attribute consistency]

• If **temporary or shapefile** format is selected then the attribute of merged lines is randomly chosen from the set of merged lines. 

• In **postgis format** the attributes of merged lines are converted to arrays of unique values of their ancestors. 

**5. End nodes can be dangles (no crossing)**

**6. Where lines intersect without nodes there is no crossing**

The option to create unlinks layer provides a way to create a point layer at crossing point of lines, this includes crossing point where the features share a vertex or not. When tested with OpenStreetMap the unlinks layer creates more points than necessary as unlinked features do not share vertices where they cross. 

This is different in OS Open Roads dataset where unlinked lines do share a vertex. The intention here is to make a separate unlinks tool that can be run before or after the cleaning process, as necessary. [Issue #31 Unlinks incorrect with OSM datasets](https://github.com/OpenDigitalWorks/Rcl-topology-cleaner/issues/31)

**7.Isolated lines are removed**
Lines that are not connected to any other line in the system are deleted.