# Serafin
A Serafin file contains a mesh (nodes and triangular elements) with a set of variables (at least one) and eventually multiple frames.
It is used for 2D and 3D Telemac results.

See Telemac documentation for more details.

# BlueKenue file formats
See BlueKenue documentation for more details.

## i2s
2D Line sets (open and/or closed).

## i3s
3D Line sets (open and/or closed).

# Shape
Association of a **geometry** and some attributs.

Supported shapefile types:
  * Points set: Point, PointZ, PointM, MultiPoint, MultiPointZ, MultiPointM
  * Lines set:
    * open: Polyline, PolylineZ, PolylineM
    * closed: Polygon, PolygonZ, PolygonM
