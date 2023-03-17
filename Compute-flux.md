* load <a href="File formats#Serafin">2D Serafin file</a>
* load file (<a href="File formats#shp">shp</a> or <a href="File formats#i2s">i2s</a> file format) with a set of polylines
* select [flux computation](#possible-flux-computations) (and specify optional time sampling)
* export temporal fluxes

Conventions:
* polylines are numbered from the input file order starting at 1
* flux thourgh a cross-section is positive if it is designed from left to right bank (ie. cross-section normal vector is oriented at 90° of the original cross-section in the anticlockwise direction)

## Possible flux computations

Depending on variables which are in input Serafin files, following flux computations are available:
<table>
	<tr>
		<th>(X, Y) Vector field</th>
		<th>Heigth</th>
		<th>Scalar</th>
		<th>Result</th>
		<th>Unit</th>
	</tr>
	<tr>
		<td>-</td>
		<td>H</td>
		<td>-</td>
		<td>Cross sectional area</td>
		<td>m²</td>
	</tr>
	<tr>
		<td>(U, V)</td>
		<td>H</td>
		<td>-</td>
		<td rowspan="4">Liquid flux</td>
		<td rowspan="4">m³/s</td>
	</tr>
	<tr>
		<td>(I, J)</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td>-</td>
		<td>H</td>
		<td>M</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>Q</td>
	</tr>
	<tr>
		<td>(QSX, QSY)</td>
		<td>-</td>
		<td>-</td>
		<td rowspan="3">Total solid flux</td>
		<td rowspan="3">m³/s</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>QS</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>QS CLASS *</td>
	</tr>
	<tr>
		<td>(QSBLX, QSBLY)</td>
		<td>-</td>
		<td>-</td>
		<td rowspan="3">Bed load solid flux</td>
		<td rowspan="3">m³/s</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>QSBL</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>QS BEDLOAD CL*</td>
	</tr>
	<tr>
		<td>(QSSUSPX, QSSUPY)</td>
		<td>-</td>
		<td>-</td>
		<td rowspan="3">Suspension solid flux</td>
		<td rowspan="3">m³/s</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>QSSUSP</td>
	</tr>
	<tr>
		<td>-</td>
		<td>-</td>
		<td>QS SUSP. CL*</td>
	</tr>
	<tr>
		<td>(U, V)</td>
		<td>H</td>
		<td>T</td>
		<td>Solid flux</td>
		<td>kg/s</td>
	</tr>
</table>
* is the index of the sediment in case of multi-class approch.

> :information_source: **Solid** fluxes are also expressed in **m3/s** and correspond to the volume of solids (i.e. without void).

> :warning: Some solid flux computations might correspond to the maximum sediment transport capacity.
> Therefore beware of the meaning of the variables which are used for the flux computation.
