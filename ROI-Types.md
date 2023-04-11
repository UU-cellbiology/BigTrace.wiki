## Point3D

Represents a sphere around a single point in 3D.

## Polyline3D

Represents a set of points connected by straight lines (or by interpolating spline).

## LineTrace3D

Represents a set of points connected by curved segments following maximum "tubeness".  
See **[[Semi-auto-tracing]]** page for details of the user interface.

## CrossSection3D

Represents a plane fitted to a set of points. It is limited to the part of the plane crossing the dataset.  
Since a plane is defined by a minimum of three points, the cross-section plane will not be shown until at least three points are added.  
If more than three points are added, the position of the plane is defined by [singular value decomposition](https://en.wikipedia.org/wiki/Singular_value_decomposition), see [this link](https://math.stackexchange.com/questions/99299/best-fitting-plane-given-a-set-of-points) for details.