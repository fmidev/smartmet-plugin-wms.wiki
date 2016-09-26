<table>
<tr>
<th>Product configuration file </th>
<th> Produced image </th>
<th colspan="2"> Description </th> 



|Product configuration file |Produced image |
|---------------------------|---------------|
|<pre><code>{ // *** Product 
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
} </code></code>| [[images/scandinaviamosaic.png]]|


