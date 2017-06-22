The tool deal with errors in geometries of features and its topological relationships. 

## Geometry

••1. Geometry must be valid••
- The validity is checked using python wrapper for GEOS geometry engine.
- Points are also invalid features for a network, supposing that a network is composed only of edges from a graph perspective.

**2. Geometry must be single part**
- Multiparts geometries, usually combined sets of 

## Topology

**1. Must not have duplicate features**
- If many features have the same geometry, only one feature is kept chosen randomly. 

**2. Must not have overlapping features**
- Overlapping features are eliminated. The overlapping section between features is cleaned by keeping only one feature similarly to the removal of duplicate features. 

**3. End nodes of lines at crossings must touch**
- Lines must be split at vertices that intersect end nodes of other lines.
- Lines must be split at vertices that intersect vertices of other lines.
- Lines must be split where they intersect themselves.

**4. Crossings must have more than two end nodes, or nodes become vertices (affects check attribute consistence)**
- Lines are merged between intersections, to create single links between junctions. This changes attribute consistency with the output type specified by the user. 
§∞¢•ªº∞¢¶If temporary or shapefile format is selected then the attribute of merged lines is randomly chosen from the set of merged lines. In postgis format the attributes of merged lines are converted to arrays of unique values of their ancestors. 

**5. End nodes can be dangles (no crossing)**

**6.**

**7. Where lines intersect without nodes there is no crossing**