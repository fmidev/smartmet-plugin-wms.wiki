
## Smartmet plugin WMS (Dali & WMS)
 

A Web Map Service (WMS) is a standard protocol developed by the <a
href="http://www.opengeospatial.org">Open Geospatial Consortium</a>
for serving georeferenced map images which a map server generates
using data from a Geographical Information System (GIS) database over
the Internet.


The WMS/Dali plugin offers a convenient way to fetch the
meteorological, climatological and geographical images over the Web
using the HTTP protocol. These images can be delivered in several
formats such as SVG, PNG, etc. The WMS/Dali plugin fetches the image
data from the Smartmet Server engines such as QEngine, ObsEngine,
GeoEngine, etc.

The Dali plugin implements the Web Map Server (WMS) interface
specified by Open Geospatial Consortium, Inc. In addition, it has own
native HTTP interface that enables more advanced requests than the WMS
interface. The usage of the WMS interfaces is described in the <a
href="http://www.opengeospatial.org/standards/wms"> Web Map Server
specification</a>.  In this document we concentrate to describe the
usage of the native interface.

### 1.1 Dali Request
A typical Dali request contains the following parameters:

1.  Customer and product
2.  Data time 
3.  Response type (svg, png etc.) and response formatting parameters.

These parameters are delivered to the Dali plugin in the URL of the
HTTP request. For example, the following request fetches
forecasted temperature for northern Europe:
<pre><code>
http://data.fmi.fi/dali?customer=customerX&product=temperature&time=201605020900&type=png
</code></pre>

[[images/lampotila.png]]

The request query starts with a “service location?” (here
http://data.fmi.fi/dali), and is followed by one or more parameters
given as name-value pairs separated by the ampersand (&)
character. The format of the parameters is similar to that of HTTP GET
request.

If the request processing fails for some reason then the Dali plugin
returns a HTTP error message (“Bad Request”, “Wrong parameters”, etc.)
to the client.

###1.2 2.3 Customer and product
When requesting an image from the Dali plugin we are actually requesting a product defined for a certain customer. The customer is defined by the "customer" parameter in the HTTP request. Usually the value of this parameter refers to a directory where the product configuration files of the current customer are stored.

A product  consists of one or multiple views which are merged into single image. The figure below shows a product called "scandinaviamosaic", which contains four different views (temperature, cloudiness, rain amount, moisture).
[[images/scandinaviamosaic.png]]

A product can contain several views that are merged together into a single image / product. A view can contain several graphical layers that are merged together into a single view. The figure below shows how four different layers are merged into a  single view. 

[[images/four_to_one.png]]

The requested product is defined by the "product" parameter in the HTTP request. Usually the value of this parameter refers to a product file stored into the customer product directory.

###Producer Definition
#### Product Configuration

There can be thousands of different products defined for the Dali plugin. Each product has its own configuration file, which is used in order to define values for the attributes needed when constructing the final image. 
The table below shows an example of a product configuration file and the image that is returned when this product is requested. 
<table>
<tr>
<th>Product configuration file </th>
<th> Produced image </th>
<tr><td rowspan="40">
<pre><code><font size="1">
{ // *** Product 
 "title": "MyRedMap",
   "projection":
    {
      "xsize": 300,
      "ysize": 550,
       "crs": "EPSG:2393", 
       "bboxcrs": "EPSG:4326", 
       "cy": 64.8,
       "cx": 25.4,
       "resolution": 2.5
    },
   "views": [
    {  // *** View 1 
     "layers": [
      {//** Layer1: Light blue background
        "layer_type": "background",
         "attributes":
          {
	    "stroke": "none",
	     "fill": "rgb(190,230,255)" 
	   }
				},
        {//** Layer2: Red map with black borders
	  "layer_type": "map",
	    "map":  
	      {
		"schema": "esri",
		"table": "europe_country_wgs84"
	      },
	     "attributes":
	      {
		"class": "Europe",
		"stroke": "black",
		"stroke-width": "0.5",
		"fill": "rgb(255,0,0)" 
	      }
	    }
         ]
     }
  ]
}</font></code></pre></td><td>[[images/product_image_ex1.png]]</td></tr>
</table>


The product configuration files are written in Java Script Object Notation (JSON). In order to create your own product configuration files you just need to know what attributes are used on different configuration levels, i.e.,  what attributes can be given on the product level, on the view level and on the layer level. These attributes are described later in this chapter. 


The attribute description for each attribute  consists of the attribute name, the attribute type, the default value and a short description of the attribute usage. In the attribute description the attribute type can be defined in the following ways:

|Type|Description|
|----|-----------|
|(string)|A string with no default value. Not giving a value to the string may be considered as an error if the  title for the SVG is not defined, or may be an error for  if no default symbol name is given for a legend.|
|string|A string. Usually this variable needs to be defined, for example qid to give an ID to isobands. The string may also have a default value, for example the default separator for a LegendLabels is an "en dash" (Unicode 2013).|
|_Structure_|When the type is a structure name then the attribute value is defined as a structure, or the value is a reference to a such structure. For example "projection" -attribute is defined to be the type of  Projection structure, which means that it contains a list of attributes defined for the Projection structure. |
|[_Structure_]|An array of structures. The type of the structure is defined inside the brackets. For example an attribute which type is [Layer] contains an array of Layer structures.|
|{string:string}|A map from names to values.|
|{string:string:string}|A map from principal names to a map of name-value pairs.|


<b>3.1.1 Shared attributes </b>

There are some upper level attributes that can be used also on the lower level in the hierarchy. For example, some attributes defined on the product level are visible also on the view and layer levels. These levels can directly use these upper level attribute values or override the values with their own values. These attributes can be overridden also by the request parameters. For example, the "language" attribute can be overridden by using the "language" parameter in the request.

The table below contains a list of attributes that are shared from the top level to the lower levels. 


|Name|Type|Default value|Description|
|----|----|-------------|-----------|
|language|(string)|config:language|Language code. The code does not need to follow ISO 639-1 or other similar standards, it is merely a code name.|
|customer|(string)|config:customer|The customer name. The customer setting defines the subdirectory in the Dali configuration directory from which the JSON, CSS and SVG includes are taken, unless an absolute path is given for a JSON include.|
|producer|(string)|config:model|The producer name to be used when querying data from QEngine.|
|time|(string)| |The time in any string format recognized by the MacGyver time parser (ISO-format, SQL, timestamps, epoch times, offsets from current time).|
|time_offset|(int)| |The time offset in minutes to be added to the time. The principal time is usually set at the top most level (Product), and a time_offset is then used to modify it for different views of data.|
|projection|_Projection_| |The Projection structure.|


<b>3.1.2 Product level attributes</b>

The product level is the highest structural level used in the product configuration file. The product attributes are used in order to define product level properties for the current product. On the other hand, the product attributes define the substructures related to the current product. 

The table below contains a list of attributes that can be defined for the product. 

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


<b>3.1.3 Views </b>

A product can contain several views that are merged together into single image / product. The product level attribute "views" are used in order to define an array of the _View_ structures for the product. Each view must have its own _View_ structure in this array. The _View_ structure is used in order to define the view level attributes and the lower level structures (i.e. layers).

The table below contains a list of the attributes that can be defined in the _View_ structure. 

|Name|Type|Default value|Description	|
|qid|(string)|-|An identifier for the view. Normally something simple such as "view1" or "v1".|
|attributes|_Attributes_|-|The SVG attributes for the View level <g>...</g> group.|
|layers|_[Layer]_|-|An array of the _Layer_ structures needed in order to construct the view.|


<b>3.1.4 Layers </b>

A view can contain several layers that are merged together into single view. The view level attribute "layers" are used in order to define an array of the Layer structures for the view. Each layer must have its own Layer structure in this array. 
The Layer structure is used in order to define layer level properties. The most important attribute on the layer level is the "layer_type" attribute, which defines the type of the current layer. At the same time it defines indirectly which layer module the Dali plugin should use in order to create an image for the current layer. 
On the other hand, the layer type tells us which other attributes we should define for the current layer. In other words, if the layer type is for example "isoband" then we should define on this level also all isoband layer related attributes.
All the layers share some common attributes. In addition, each layer type has its own attributes. The table below contains a list of attributes that are common in all layers.  

<table>
<tr>
<th>Name </th>
<th>Type </th>
<th>Default Value </th>
<th colspan="2"> Description </th></tr>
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
<tr><td>maxresolution</td><td>(double)</td><td>-</td><td colspan="2">Maximum resolution of the projection for the layer to be generated at all.</td></tr>
</table>

Notice that the term "resolution" used above might be a little bit misleading in this case, since it refers to the number of kilometers represented by one pixel. Hence the higher the resolution the worse the accuracy of the image actually is. The actual condition to be satisfied is minresolution <= resolution < maxresolution, where one or both of the limits may be missing.

<b>3.1.4.1 BackgroundLayer </b>
The background layer is used in order to create a background for the current view. So it  is usually the lowest layer in the view. 

The table below shows  a simple example on implementing the background layer.

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer </th>
<tr><td rowspan="40">
<pre><code><sub>
{ // *** Product
  "title": "MyLightBlueBackground",
  "projection":
   {
     "xsize": 300,
      "ysize": 550,
      "crs": "EPSG:2393",
      "bboxcrs": "EPSG:4326",
      "cy": 64.8,
      "cx": 25.4,
      "resolution": 2.5
   },
   "views": [
       {  // *** View 1
       "layers": [
        { // **** Layer 1 : Light blue background
           "layer_type": "background",
           "attributes":
           {
               "stroke": "none",
               "fill": "rgb(190,230,255)"
           }
        }
       ]
     }
    ]
}</sub></code></pre></td><td>[[images/light_blue_background.png]]</td></tr>
</table>

The background layer has no attributes than the generic Layer or Properties attributes. The layer exists merely to obtain the "xsize" and "ysize" attribute values for a rectangle element so that the background can be filled with a value.

<b>3.1.4.2 MapLayer</b>

The table below shows  a simple example on implementing the  the map layer.

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer</th>
<tr><td rowspan="40">
<pre><code><sub>
{ // *** Product
   "title": "MyMap",
   "projection":
   {
      "xsize": 300,
      "ysize": 550,
      "crs": "EPSG:2393",
      "bboxcrs": "EPSG:4326",
      "cy": 64.8,
      "cx": 25.4,
      "resolution": 2.5
   },
   "views": [
    {
     "layers": [
    {
       "layer_type": "map",
       "map":
       {
        "schema": "esri",
        "table": "europe_country_wgs84"
       },
       "attributes":
       {
        "class": "Europe"
       }
    } ]
  }]
 }</sub></code></pre></td><td>[[images/map_layer_ex.png]]</td></tr>
</table>


The table below contains a list of attributes that can be defined for the map layer in addition to the common layer attributes.

<b>MapLayer</b>

|Name | Type |Default value| Description|
|-----|------|-------------|------------|
|map  |Map   | -           |The Map structure|


<b>3.1.4.2 LocationLayer</b>

The table below shows  a simple example on implementing the  the map layer.

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer</th>
<tr><td rowspan="40">
<pre><code><sub>
{ // *** Product
      "title": "MyCities",
   "projection":
  {
      "xsize": 300, "ysize": 550, "crs": "EPSG:2393",
      "bboxcrs": "EPSG:4326", "cy": 64.8, "cx": 25.4,
      "resolution": 2.5
   },
   "views": [
     { // *** View 1
     "attributes": {   "id": "view1" },
     "layers": [
    { // *** Layer 1 : Map
      "layer_type": "map",
      "map":
       {
        "schema": "esri",
        "table": "europe_country_wgs84"
       },
       "attributes":
       {
        "class": "Europe"
       }
    },
    { // *** Layer 2: Cities
      "qid": "cities",
       "layer_type": "location",
        "keyword" : "ely_cities",
           "css": "maps/map.css",
        "symbols":
       {
          "default": [
         {
            "hilimit": 1000000,
            "symbol": "city"
         },
         {
            "lolimit": 1000000,
            "symbol": "bigcity"
         }],
         "PPLC": [
         {
            "symbol": "capital"
         } ]
        }
    } ]
  } ]
}</sub></code></pre></td><td>[[images/location_layer_ex.png]]</td></tr>
</table>