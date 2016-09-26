<table>
<tr>
<th>Name </th>
<th>Type </th>
<th>Default Value </th>
<th ciolspan="2"> Description </th></tr>
<tr><td>Name</td><td>Type</td><td>Default value</td><td colspan="2">Description</td></tr>
<tr><td>qid</td><td>(string)</td><td>-</td><td colspan="2">An identified for the layer. Normally something simple such as "layer1" or "t2mlayer" or just "l1".</td></tr>
<tr><td>css</td><td>(string)</td><td>-</td><td colspan="2">An external CSS file to be included into the style section. For example: "isobands/temperature.css".</td></tr>
<tr><td>attributes</td><td>_Attributes_</td><td>-</td><td colspan="2">The SVG attributes for the Layer level top SVG tag. Often the tag is &lt;g&gt;, but may be any other tag too for example when layer_type=tag is used.</td></tr>
<tr><td rowspan="17">layer_type</td><td rowspan="17">(string)</td><td rowspan="17">"tag"</td><td colspan="2">The type of the layer.</td></tr>
<tr><td><b>Value</b></td><td><b>Layer</b></td></tr>
<tr><td>background</td><td>BackgroundLayer</td></tr>
<tr><td>map</td><td>MapLayer</td></tr>
<tr><td>location</td><td>LocationLayer</td></tr>
<tr><td>isoband</td><td>IsobandLayer</td></tr>
<tr><td>isoline</td><td>IsolineLayer</td></tr>
<tr><td>symbol</td><td>SymbolLayer</td></tr>
<tr><td>arrow</td><td>ArrowLayer</td></tr>
<tr><td>number</td><td>NumberLayer</td></tr>
<tr><td>legend</td><td>LegendLayer</td></tr>
<tr><td>time</td><td>TileLayer</td></tr>
<tr><td>tag</td><td>TagLayer</td></tr>
<tr><td>transition</td><td>TransitionLayer</td></tr>
<tr><td>windrose</td><td>WindRoseLayer</td></tr>
<tr><td>postgis</td><td>PostGISLayer</td></tr>
<tr><td>icemap</td><td>IceMApLayer</td></tr>
<tr><td>minresolution</td><td>(double)</td><td>-</td><td colspan="2">Minimum resolution of the projection for the layer to be generated at all.</td></tr>
</table>

|Name|Type|Default value|Description|
|----|----|-------------|-----------|
|svg_tmpl|(string)|config:template|The CTPP2 template to be used for generating the SVG image.|
|qid|(string)|-|An identifier for the product. Usually this can be left empty.|
|width|(int)|projection.xsize|The width of the SVG image. If the product contains only one view with no transformations, the default value will be taken from the Product projection xsize variable.|
|height|(int)|projection.ysize|The height of the SVG image. If the product contains only one view with no transformations, the default value will be taken from the Product projection ysize variable.|
|title|(string)|-|The title of the generated SVG image.|
|attributes|_Attributes_|-|The SVG image attributes for the product level <g>...</g> group.|
|defs|_Defs_|-|The SVG image header definitions (styles, symbols, paths not to be drawn directly etc). This information is defined as the Defs structure, which is described in the next chapter.|
|views|_[View]_|-|An array of the View structures used in the SVG image. Usually a product has only one View structure which shares the projection defined on the product level. |

