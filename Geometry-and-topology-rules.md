Geometry:

1. Geometry must be valid
2. Geometry must be single part

Topology:

1. Must not have duplicate features
2. Must not have overlapping features
3. End nodes of lines at crossings must touch
4. Crossings must have more than two end nodes, or nodes become vertices (must check attribute consistence)
5. End nodes can be dangles (no crossing)
6. Lines must be split at vertices that intersect end nodes of other lines
7. Where lines intersect without nodes there is no crossing
