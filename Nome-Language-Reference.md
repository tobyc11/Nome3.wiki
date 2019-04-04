# Generators

`point id (x y z) endpoint`

Defines a point at the specified location.

`polyline id (point1 point2 point3...) [closed] endpolyline`

Define a polyline from a list of points; you can optionally make it closed, i.e., the last point connects back to the first.

`face id (point1 point2 point3...) [surface surface_id] endface`

Define a face from a list of points; front face uses counter clockwise winding.

`object id (face1 face2 polyline3...) endobject`

Define a mesh from a list of faces and polylines.

`mesh id face...endface face...endface endmesh`

This is similar to the object generator, except you get to define inlined faces.

`circle id (n ro) endcircle`

Defines a circle with `n` line segments and `ro` radius.

`funnel id (n ro ratio h) endfunnel`

Defines a funnel with `n` sides, `ro` radius. `ratio` specifies the ratio between the top ring and the bottom ring, and `h` is the height.

`tunnel id (n ro ratio h) endtunnel`

Defines a tunnel with `n` sides, `ro` radius. `ratio` specifies the ratio between the two rings at the ends and the middle ring, and `h` is the height.

`beziercurve id ( point_idlist ) slices numSlices endbeziercurve`

Defines a bezier curve from a list of control points.

`bspline{order} id ( point_idlist ) [closed] slices numSlices endbspline{order}`

Defines a B-spline from a list of control points; you can optionally make it closed. Please replace `{order}` with an integer.

# Scene Graph

`instance name generator_or_group rotate (x y z) (degree) scale (x y z) translate (x y z) endinstance`

`group name instance...endinstance endgroup`