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

## Input/Output

### Load files

<table>
  <tr>
    <th>Tools</th>
    <th>Parameter(s)</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>Load Serafin 2D</td>
    <td>-</td>
    <td>Serafin 2D</td>
  </tr>
  <tr>
    <td>Load Serafin 3D</td>
    <td>-</td>
    <td>Serafin 3D</td>
  </tr>
  <tr>
    <td>Load Reference Serafin</td>
    <td>-</td>
    <td>Serafin 2D single frame (for <code>Project B on A</code>)</td>
  </tr>
  <tr>
    <td>Load 2D Polygons</td>
    <td>-</td>
    <td>2D Polygons</td>
  </tr>
  <tr>
    <td>Load 2D Open Polylines</td>
    <td>-</td>
    <td>2D Open Polylines</td>
  </tr>
  <tr>
    <td>Load 2D Points</td>
    <td>-</td>
    <td>2D Points</td>
  </tr>
</table>

To load a Serafin file which is written by this tools, see `Write Serafin`.

### Write files

<table>
  <tr>
    <th>Tools</th>
    <th>Input(s)</th>
    <th>Parameter(s)</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>Write LandXML</td>
    <td>Serafin 2D single frame and single variable</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Write shp</td>
    <td>Serafin 2D single frame</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Write vtk</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Write Serafin</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>Serafin 2D/3D</td>
  </tr>
</table>

## Basic operations

<table>
  <tr>
    <th>Tools</th>
    <th>Input(s)</th>
    <th>Parameter(s)</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>Select Variables</td>
    <td>Serafin 2D/3D</td>
    <td>Output variables</td>
    <td>Serafin 2D/3D</td>
  </tr>
  <tr>
    <td>Select Time</td>
    <td>Serafin 2D/3D</td>
    <td>sampling period, first and last frame</td>
    <td>Serafin 2D/3D</td>
  </tr>
  <tr>
    <td>Select Single Time</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>Serafin 2D/3D single frame</td>
  </tr>
  <tr>
    <td>Select First Frame</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>Serafin 2D/3D single frame</td>
  </tr>
  <tr>
    <td>Select Last Frame</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>Serafin 2D/3D single frame</td>
  </tr>
  <tr>
    <td>Add Rouse Numbers</td>
    <td>Serafin 2D</td>
    <td>Settling velocity</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>Convert to Single Precision</td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Add Transformation</td>
    <td>Serafin 2D/3D</td>
    <td>transformation file and input/output reference frames</td>
    <td>-</td>
  </tr>
</table>

## Operators

<table>
  <tr>
    <th>Tools</th>
    <th>Input(s)</th>
    <th>Parameter(s)</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>Max, Min, Mean</td>
    <td>Serafin 2D multiple frames</td>
    <td>-</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>SynchMax</td>
    <td>Serafin 2D multiple frames</td>
    <td>Reference variable</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>Project B on A</td>
    <td><p>A) Serafin 2D or Reference Serafin<br />B) Serafin 2D</p></td>
    <td>-</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>A Minus B</td>
    <td><p>A) Serafin 2D<br />B) Serafin 2D</p></td>
    <td>-</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>B Minus A</td>
    <td><p>A) Serafin 2D<br />B) Serafin 2D</p></td>
    <td>-</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>Max(A,B)</td>
    <td><p>A) Serafin 2D<br />B) Serafin 2D</p></td>
    <td>-</td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>Min(A,B)</td>
    <td><p>A) Serafin 2D<br />B) Serafin 2D</p></td>
    <td>-</td>
    <td>Write Serafin</td>
  </tr>
</table>

## Calculations

<table>
  <tr>
    <th>Tools</th>
    <th>Input(s)</th>
    <th>Parameter(s)</th>
    <th>Output</th>
  </tr>
  <tr>
    <td><a href="#compute-arrival-duration">Compute Arrival Duration</a></td>
    <td>Serafin 2D multiple frames</td>
    <td>
      <ul>
        <li>Conditons on some variable</li>
        <li>time format</li>
      </ul>
    </td>
    <td>Write Serafin</td>
  </tr>
  <tr>
    <td>Compute Volume</td>
    <td>Serafin 2D</td>
    <td>Add positive/negative volume</td>
    <td>CSV</td>
  </tr>
  <tr>
    <td>Compute Flux</td>
    <td>Serafin 2D</td>
    <td><a href="Compute-flux#possible-flux-computations">Flux computation</a></td>
    <td>CSV</td>
  </tr>
  <tr>
    <td>Interpolate on Points</td>
    <td><p>A) Serafin 2D<br />B) 2D Points</p></td>
    <td>-</td>
    <td>CSV</td>
  </tr>
  <tr>
    <td>Interpolate along Lines</td>
    <td><p>A) Serafin 2D<br />B) 2D Open Polylines</p></td>
    <td>-</td>
    <td>CSV</td>
  </tr>
  <tr>
    <td>Project Lines</td>
    <td><p>A) Serafin 2D<br />B) 2D Open Polylines</p></td>
    <td>-</td>
    <td>CSV</td>
  </tr>
</table>

## Visualization

<table>
  <tr>
    <th>Tools</th>
    <th>Input(s)</th>
    <th>Parameter(s)</th>
  </tr>
  <tr>
    <td><a href="#show-mesh">Show Mesh</a></td>
    <td>Serafin 2D/3D</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Locate Points</td>
    <td><p>A) Serafin 2D/3D<br />B) 2D Points</p></td>
    <td>-</td>
  </tr>
  <tr>
    <td>Locate Open Lines</td>
    <td><p>A) Serafin 2D/3D<br />B) 2D Open Polylines</p></td>
    <td>-</td>
  </tr>
  <tr>
    <td>Locate Polygons</td>
    <td><p>A) Serafin 2D/3D<br />B) 2D Polygons</p></td>
    <td>-</td>
  </tr>
  <tr>
    <td>Volume Plot</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Flux Plot</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Point Plot</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Point Attribute Table</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>MultiVar Line Plot</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>MultiFrame Line Plot</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Project Lines Plot</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Vertical Cross Section</td>
    <td><p>A) Serafin 3D<br />B) 2D Open Polylines</p></td>
    <td>
      <ul>
        <li>select variable</li>
        <li>select section</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Vertical Temporal Profile 3D<td>
    <td><p>A) Serafin 3D<br />B) 2D Points</p></td>
    <td>
      <ul>
        <li>select variable</li>
        <li>select point</li>
      </ul>
    </td>
  </tr>
</table>

## Calculations

### Compute Arrival Duration
[[https://github.com/CNR-Engineering/TelTools_media/blob/master/gui/png/workflow_compute_arrival_duration.png|alt=Compute Arrival Duration]]

## Visualization

### Show Mesh
[[https://github.com/CNR-Engineering/TelTools_media/blob/master/gui/png/workflow_show_mesh.png|alt=Show Mesh]]

### Visualize Scalars
[[https://github.com/CNR-Engineering/TelTools_media/blob/master/gui/png/workflow_visualize_scalars.png|alt=Visualize Scalars]]

### Visualize Vectors
[[https://github.com/CNR-Engineering/TelTools_media/blob/master/gui/png/workflow_visualize_vectors.png|alt=Visualize Vectors]]
