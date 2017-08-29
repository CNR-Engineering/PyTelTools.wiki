File formats are documented on a [separate document](File-formats).

# Points set

<table>
  <tr>
    <th>Input</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>xyz</td>
    <td>xyz PointZ csv</td>
  </tr>
  <tr>
    <td>Point</td>
    <td>Point PointZ csv</td>
  </tr>
  <tr>
    <td>PointZ</td>
    <td>Point PointM PointZ xyz csv</td>
  </tr>
  <tr>
    <td>PointM</td>
    <td>PointM PointZ csv</td>
  </tr>
  <tr>
    <td>MultiPoint</td>
    <td>MultiPoint Point csv</td>
  </tr>
  <tr>
    <td>MultiPointZ</td>
    <td>MultiPointZ PointZ csv</td>
  </tr>
  <tr>
    <td>MultiPointM</td>
    <td>MultiPointM PointM csv</td>
  </tr>
</table>

# Lines set (open and closed)

<table>
  <tr>
    <th>Input</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>i2s</td>
    <td>i2s Polyline Polygon csv</td>
  </tr>
  <tr>
    <td>i3s</td>
    <td>i2s i3s PolylineZ PolygonZ csv</td>
  </tr>
  <tr>
    <td>Polyline</td>
    <td>Polyline PolylineZ i2s csv</td>
  </tr>
  <tr>
    <td>PolylineZ</td>
    <td>Polyline PolylineZ i2s i3s csv</td>
  </tr>
  <tr>
    <td>PolylineM</td>
    <td>PolylineM PolylineZ i2s i3s csv</td>
  </tr>
  <tr>
    <td>Polygon</td>
    <td>Polygon PolygonZ i2s csv</td>
  </tr>
  <tr>
    <td>PolygonZ</td>
    <td>Polygon PolygonZ i2s i3s csv</td>
  </tr>
  <tr>
    <td>PolygonM</td>
    <td>PolygonM PolygonZ i2s i3s csv</td>
  </tr>
</table>

# Output parameters

For a given input file format and depending on the output file format, some **parameters** are necessary to build the output.
* _Attribute name_: specify attribute name to write elevation for PointZ(M) outputs
* _Fill Z with_: select the attribute (or Z geometry coordinate) to fill Z
* _Fill M with_: select the attribute (or M value from the geometry) to fill M
* _Fill attribute with_: ?FIXME

Lines can be **resampled by maximum length** with a **constant** value or an **attribute** (whose value may vary from each line). Each resampled line corresponds to  its original points populated with intermediate points to insure that all consecutive points are less distant than the maximum length (maximum length could not be less or equal to zero).

# Interface
[[https://github.com/CNR-Engineering/PyTelTools_media/blob/master/gui/png/Convert_geom_files_Points_A.png|alt=Convert geom files A]]
[[https://github.com/CNR-Engineering/PyTelTools_media/blob/master/gui/png/Convert_geom_files_Points_B.png|alt=Convert geom files B]]
