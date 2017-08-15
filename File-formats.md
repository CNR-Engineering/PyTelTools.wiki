# Serafin
A Serafin file contains a mesh (nodes and triangular elements) with a set of variables (at least one) and eventually multiple frames.
It is used for 2D and 3D Telemac results.

See Telemac documentation for more details.

# BlueKenue file formats
See BlueKenue documentation for more details.

## xyz
3D Point sets (ASCII file with X, Y, Z coordinates).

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

# LandXML
A custom XML export (close to LandXML standard) is provided for 2D Serafin.
It can be used as an intermediate file to build a TIN (Triangulated Irregular Network) with ArcMap.

# VTK
2D and 3D Serafin files can be written in VTK (Visualization Toolkit library).

Only ASCII files are supported (binaries are not yet implemented).
