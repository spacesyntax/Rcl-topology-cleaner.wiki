Geometry:
* Geometry must be valid
* Geometry must be single part

Topology:
* Must not have duplicate features
* Must not have overlapping features
* End nodes of lines at crossings must touch
* Crossings must have more than two end nodes, or nodes become vertices (must check attribute consistence)
* End nodes can be dangles (no crossing)
* Lines must be split at vertices that intersect end nodes of other lines
* Where lines intersect without nodes there is no crossing
