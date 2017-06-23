The tool deal with errors in geometries of features and their topological relationships. 

## Geometry

1. Geometry must be **valid**. 

2. Must not have **points**

3. Geometry must be **single part**

## Topology

1. Must not have **duplicates features**
- If many features have the same geometry only one feature is kept. 

2. Must not have **overlapping features**
- Overlapping features are eliminated. The overlapping section between features is cleaned by keeping only one feature similarly to the removal of duplicate features. 

3. **End nodes** of lines at crossings **must touch**
- Lines must be split at vertices that intersect end nodes of other lines.
- Lines must be split at vertices that intersect vertices of other lines.
- Lines must be split where they intersect themselves.

4. Crossings must have more than two end nodes, or nodes become vertices **

**5. Where lines intersect without nodes there is no crossing**

**6.Isolated lines are removed**
