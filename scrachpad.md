|Product| | | |
|-------||||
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

