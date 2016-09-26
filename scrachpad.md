<table>
<tr>
<th>Product configuration file </th>
<th> Produced image </th>
<tr><td rowspan="40">
<pre><code><small><small><small>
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
}</small></small></small></code></pre></td><td>[[images/scandinaviamosaic.png]]</td></tr>
</table>



