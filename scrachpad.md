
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

