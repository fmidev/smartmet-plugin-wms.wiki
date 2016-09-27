<b>3.1.4.1 BackgroundLayer </b>
The background layer is used in order to create a background for the current view. So it  is usually the lowest layer in the view. 

The table below shows  a simple example on implementing the background layer.

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer </th>
<tr><td rowspan="40">
<pre><code><sub>
{ // ** Product 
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
	    {//** Layer1: Light blue background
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
}
}</sub></code></pre></td><td>[[images/light_blue_background.png]]</td></tr>
</table>


<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer</th>
<tr><td rowspan="40">
<pre><code><sub><sub>
{ 
{// ** Product
   "title": "MyCities",
   "projection": 
     {
      "xsize": 300, "ysize": 550, "crs": "EPSG:2393", 
      "bboxcrs": "EPSG:4326", "cy": 64.8, "cx": 25.4,
      "resolution": 2.5
     },
    "views": [
      { // *** View 1
	"attributes": { "id": "view1" },
        "layers": [
	   { //** Layer 1 : Map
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
}</sub></sub></code></pre></td><td>[[images/location_layer_ex.png]]</td></tr>
</table>