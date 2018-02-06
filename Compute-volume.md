Compute volumes defined by a upper and lower values in polygons for all frames. Upper values corresponds to a scalar variable, whereas lower values can be zero, a constant (initial frame) or another variable.

Positive and negative volumes for each polygon can be computed in addition to the net volume.

# Typical volume computations
<table>
	<tr>
		<th>Upper values</th>
		<th>Lower values</th>
		<th>Interpretation</th>
	</tr>
	<tr>
		<td>WATER DEPTH</td>
		<td>0</td>
		<td rowspan="2">Liquid volume</td>
	</tr>
	<tr>
		<td>FREE SURFACE</td>
		<td>BOTTOM</td>
	</tr>
	<tr>
		<td>BOTTOM</td>
		<td>RIGID BED</td>
		<td>Solid volume</td>
	</tr>
	<tr>
		<td>BOTTOM</td>
		<td>initial values</td>
		<td>Solid volume from beginning</td>
	</tr>
	<tr>
		<td>BED SHEAR STRESS</td>
		<td>0</td>
		<td>Bottom friction force (approx.)</td>
	</tr>
</table>

> :warning: The computed solid volumes are **apparent** and **include the void** (Depending what you want, do not forget to take into account the porosity).

# Interface

[[https://github.com/CNR-Engineering/PyTelTools_media/blob/master/gui/raw/Compute_volume_A.png|alt=Compute volume A]]
[[https://github.com/CNR-Engineering/PyTelTools_media/blob/master/gui/raw/Compute_volume_Ba.png|alt=Compute volume Ba]]
[[https://github.com/CNR-Engineering/PyTelTools_media/blob/master/gui/raw/Compute_volume_Bb.png|alt=Compute volume Bb]]
