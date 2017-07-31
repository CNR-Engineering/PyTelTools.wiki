# Principles
Two tabs for a more complete automation:
* `Mono`
  * build directed acyclic graph (DAG)
  * configure tools
  * process a single ID/folder
* `Multi`
  * process multiple IDs/folders
  * tasks parallelization

# List of tools
<table>
  <tr>
    <th>Tools</th>
    <th>Input A</th>
    <th>Input B</th>
    <th>Parameter(s)</th>
    <th>Output</th>
    <th>Remarks</th>
  </tr>
  <tr>
    <td colspan="6"><strong><em>Input/Output</em></strong></td>
  </tr>
  <tr>
    <td>Load Serafin 2D</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>Serafin 2D</td>
    <td></td>
  </tr>
  <tr>
    <td>Load Serafin 3D</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>Serafin 3D</td>
    <td></td>
  </tr>
  <tr>
    <td>Load 2D Polygons</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Load 2D Open Polylines</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Load 2D Points</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Load Reference Serafin</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Write LandXML</td>
    <td>Serafin 2D single frame and single variable</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td>gis subfolder</td>
  </tr>
  <tr>
    <td>Write shp</td>
    <td>Serafin 2D single frame</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td>gis subfolder</td>
  </tr>
  <tr>
    <td>Write Serafin</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6"><strong><em>Basic operations</em></strong></td>
  </tr>
  <tr>
    <td>Select Variables</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>Output variables</td>
    <td>Serafin 2D/3D</td>
    <td>Derived equations with US</td>
  </tr>
  <tr>
    <td>Select Time</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>sampling period, first and last frame</td>
    <td>Serafin 2D/3D</td>
    <td></td>
  </tr>
  <tr>
    <td>Select Single Time</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
    <td>Serafin 2D/3D single frame</td>
    <td></td>
  </tr>
  <tr>
    <td>Select First Frame</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
    <td>Serafin 2D/3D single frame</td>
    <td>Special case of "Select Single Time"</td>
  </tr>
  <tr>
    <td>Select Last Frame</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
    <td>Serafin 2D/3D single frame</td>
    <td>Special case of "Select Single Time"</td>
  </tr>
  <tr>
    <td>Add Rouse Numbers</td>
    <td>Serafin 2D</td>
    <td>-</td>
    <td>Fall velocity</td>
    <td>Write Serafin</td>
    <td>Requires US variable<br />Keep input variables</td>
  </tr>
  <tr>
    <td>Convert to Single Precision</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
    <td></td>
    <td>Only if input stream</td>
  </tr>
  <tr>
    <td>Add Transformation</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>transformation file and input/output reference frames</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6"><strong><em>Operators</em></strong></td>
  </tr>
  <tr>
    <td>Max, Min, Mean</td>
    <td>Serafin 2D multiple frames</td>
    <td>-</td>
    <td>-</td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td>SynchMax</td>
    <td>Serafin 2D multiple frames</td>
    <td>-</td>
    <td>Reference variable</td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td>Project B on A</td>
    <td>Serafin 2D</td>
    <td>Serafin 2D<br />Reference Serafin</td>
    <td></td>
    <td>Write Serafin</td>
    <td>All common </td>
  </tr>
  <tr>
    <td>A Minus B</td>
    <td>Serafin 2D</td>
    <td>Serafin 2D</td>
    <td></td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td>B Minus A</td>
    <td>Serafin 2D</td>
    <td>Serafin 2D</td>
    <td></td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td>Max(A,B)</td>
    <td>Serafin 2D</td>
    <td>Serafin 2D</td>
    <td></td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td>Min(A,B)</td>
    <td>Serafin 2D</td>
    <td>Serafin 2D</td>
    <td></td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6"><strong><em>Calculations</em></strong></td>
  </tr>
  <tr>
    <td>Compute Arrival Duration</td>
    <td>Serafin 2D multiple frames</td>
    <td></td>
    <td></td>
    <td>Write Serafin</td>
    <td></td>
  </tr>
  <tr>
    <td>Compute Volume</td>
    <td>Serafin 2D</td>
    <td></td>
    <td></td>
    <td>CSV</td>
    <td></td>
  </tr>
  <tr>
    <td>Compute Flux</td>
    <td>Serafin 2D</td>
    <td></td>
    <td></td>
    <td>CSV</td>
    <td></td>
  </tr>
  <tr>
    <td>Interpolate on Points</td>
    <td>Serafin 2D</td>
    <td>2D Points</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Interpolate along Lines</td>
    <td>Serafin 2D</td>
    <td>2D Open Polylines</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Project Lines</td>
    <td>Serafin 2D</td>
    <td>2D Open Polylines</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6"><strong><em>Visualization</em></strong></td>
  </tr>
  <tr>
    <td>Show Mesh</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Locate Points</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Locate Open Lines</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Locate Polygons</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Volume Plot</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Flux Plot</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Point Plot</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>