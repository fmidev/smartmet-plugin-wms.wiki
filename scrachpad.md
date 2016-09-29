###2.3 Customer and product
When requesting an image from the Dali plugin we are actually requesting a product defined for a certain customer. The customer is defined by the "customer" parameter in the HTTP request. Usually the value of this parameter refers to a directory where the product configuration files of the current customer are stored.

A product  consists of one or multiple views which are merged into single image. The figure below shows a product called "scandinaviamosaic", which contains four different views (temperature, cloudiness, rain amount, moisture).

[[images/scandinaviamosaic.png]]

A product can contain several views that are merged together into a single image / product. A view can contain several graphical layers that are merged together into a single view. The figure below shows how four different layers are merged into a  single view. 

[[images/four_to_one.png]]

The requested product is defined by the "product" parameter in the HTTP request. Usually the value of this parameter refers to a product file stored into the customer product directory.

<h3>Producer Definition </h3>
<h4>Product Configuration</h4

There can be thousands of different products defined for the Dali plugin. Each product has its own configuration file, which is used in order to define values for the attributes needed when constructing the final image. 
The table below shows an example of a product configuration file and the image that is returned when this product is requested. 

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image </th>
<tr><td rowspan="40">
<pre><code><sub>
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
        { // **** Layer 1 : Light blue background
           "layer_type": "background",
           "attributes":
           {
               "stroke": "none",
               "fill": "rgb(190,230,255)"
           }
        },
        { // ***  Layer 2 : Red map with black borders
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
|(string)|A string with no default value. Not giving a value to the string may be considered as an error if the  title for the SVG is not defined, or if no default symbol name is given for a legend.|
|string|A string. Usually this variable needs to be defined, for example, qid to give an ID to isobands. The string may also have a default value, for example, the default separator for the  LegendLabels is an "en dash" (Unicode 2013).|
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



````
<b>Caption</b>
````
|name |type |
|-----|-----|



1. Check that there is the "dali" entry listed in the "plugins" attribute. If not, you should add it.

<pre><code>
	plugins = ["dali"]
</code></pre>


2. Check that the "engines" attribute contains all required engines such as AuthEngine, Contour, GeoEngine, GIS, ObsEngine, QEngine". Notice that the "geoengine" entry must be before the "obsengine" entry because of some linking reasons such as the  ObsEngine uses the  GeoEngine's functions.

<pre><code>
	engines = ["authengine","contour","geoengine","gis","obsengine","qengine"]
</code></pre>


3. Check that there is a dedicated configuration entry for the Dali plugin. In this entry you can disable or enable the usage of the Dali plugin. In addition, we  can define the name and path of the configuration file for the Dali plugin.

<pre><code>
		dali:
		{
			disabled = false;
			configfile = "/etc/brainstorm/plugins/dali.conf"
		}

</code></pre>

<pre>
<b>Layer</b>
</pre>
<table>
<tr>
<th>Name </th>
<th>Type </th>
<th>Default Value </th>
<th colspan="2"> Description </th></tr>
<tr><td>qid</td><td>(string)</td><td>-</td><td colspan="2">An identified for the layer. Normally something simple such as "layer1" or "t2mlayer" or just "l1".</td></tr>