Installation and usage procedure are described on [README](https://github.com/CNR-Engineering/PyTelTools/blob/master/README.md).

Developper documentation is provided online at https://cnr-engineering.github.io/PyTelTools/.


# List of tools
<table>
  <tr>
    <th>Tool</th>
    <th>Inputs/options</th>
    <th>Outputs</th>
    <th>Visualization</th>
  </tr>
  <tr>
    <td><strong><a href="Extract variables">Extract variables</a></strong>: compute common derived variables and subset time frames</td>
    <td>Files:
      <ul>
        <li>2D/3D Serafin</li>
        <li>Line sets (i2s/shp)</li>
      </ul>
    </td>
    <td>2D/3D Serafin</td>
    <td>-</td>
  </tr>
  <tr>
    <td><strong><a href="Temporal analysis">Temporal analysis</a></strong></td>
    <td>Possible analysis in each node:
      <ul>
        <li>maximum, minimum or mean</li>
        <li>arrival and duration</li>
      </ul>
      File: 2D Serafin
    </td>
    <td>2D Serafin (unique frame)</td>
    <td>-</td>
  </tr>
  <tr>
    <td><strong><a href="Interpolate on points">Interpolate on points</a></strong></td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Points set (shp)</li>
      </ul>
    </td>
    <td><strong>CSV</strong> (variables and points as column, time as row)</td>
    <td>-</td>
  </tr>
  <tr>
    <td><strong><a href="Interpolate along lines">Interpolate along lines</a></strong></td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Lines set (i2s/shp)</li>
      </ul>
    </td>
    <td>CSV (columns are: Line, time, x, y, distance and each variable)</td>
    <td>
      <ul>
        <li>Multiple variables</li>
        <li>Multiple frames</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><strong><a href="Project along lines">Project along lines</a></strong></td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Lines set (i2s/shp)</li>
      </ul>
    </td>
    <td>CSV (for a unique frame, columns are: Line, x, y, distance and each variables)</td>
    <td>Multiple variables and lines (unique frame)</td>
  </tr>
  <tr>
    <td><strong><a href="Projet mesh">Projet mesh</a></strong>: project B on A</td>
    <td>Files:
      <ul>
        <li>(A) 2D/3D Serafin</li>
        <li>(B) 2D/3D Serafin</li>
      </ul>
    </td>
    <td>2D/3D Serafin</td>
    <td>-</td>
  </tr>
  <tr>
    <td><strong><a href="Compute volume">Compute volume</a></strong> in polygons</td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Polygons sets (i2s/shp)</li>
      </ul>
    </td>
    <td><strong>CSV</strong> (polygons as column and time as row)</td>
    <td>Temporal graph with multiple polygons (as color)</td>
  </tr>
  <tr>
    <td><strong><a href="Compute flux">Compute flux</a></strong> across sections</td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Polyline sets (i2s/shp)</li>
      </ul>
    </td>
    <td><strong>CSV</strong> (sections as column and time as row)</td>
    <td>Temporal graph with multiple sections (as color)</td>
  </tr>
  <tr>
    <td><strong><a href="Compare two results">Compare two results</a></strong></td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Polygon (i2s)</li>
      </ul>
    </td>
    <td>-</td>
    <td>
      <ul>
        <li>MAD (and BSS) evolution</li>
        <li>EWSD distribution</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><strong><a href="Transform coordinate system">Transform coordinate systems</a></strong></td>
    <td>(Load configuration file)</td>
    <td>(Save configuration file)</td>
    <td>GUI to define systems and transformations</td>
  </tr>
  <tr>
    <td><strong><a href="Convert geom file formats">Convert geom file formats</a></strong></td>
    <td>Point or line sets</td>
    <td>Depends on input</td>
    <td>-</td>
  </tr>
  <tr>
    <td><strong><a href="Variable Calculator">Variable Calculator</a></strong></td>
    <td>Files:
      <ul>
        <li>2D Serafin</li>
        <li>Polygon (shp)<li>
      </ul>
    </td>
    <td>2D Serafin</td>
    <td>-</td>
  </tr>
</table>
