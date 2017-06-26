File formats are documented on a [separate document](File-formats).

# Points set

<table>
  <tr>
    <th>Input</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>xyz</td>
    <td>xyz  PointZ  csv</td>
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