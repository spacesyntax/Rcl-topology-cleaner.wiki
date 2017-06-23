The tool deal with errors in geometries of features and their topological relationships. 

## Geometry

1. Geometry must be **valid**. 

2. Must not have **points**

3. Geometry must be **single part**

## Topology

1. Must not have **duplicates features**

2. Must not have **overlapping features**

3. **End nodes** of lines at crossings **must touch**

4. **Crossings must have more than two end nodes**, or nodes become vertices 

5. **Where lines intersect without nodes there is no crossing**

6. **Isolated lines** are removed
