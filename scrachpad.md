<b>3.1.4.11 TagLayer</b>

The tag layer can be used in order to add different kinds of SVG elements such as lines, rectangles, circles, text, etc. in  the view. The table below contains a simple example about the usage of the tag layer.


The table below shows a simple example  on implementing  the tag layer.

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer</th>
<tr><td rowspan="40">
<pre><code><sub>
{ // *** Product
   "title": "MyTagDemo",
   "width": 500,
   "height": 500,
   "views": [
    { // *** View 1
     "attributes":
     {
      "id": "view1"
     },
     "layers": [
     { // *** Layer 1: Yellow box with black borders
         "layer_type" : "tag",
         "tag" : "rect",
         "attributes" :
         {
        "x" : 150,
        "y" : 150,
        "width" : 200,
        "height" : 200,
        "fill" :  "yellow",
        "stroke" : "black"
         }
     },
     { // *** Layer 2 : Hello world text
         "layer_type" : "tag",
         "tag" : "text",
         "cdata" : "Hello world",
         "attributes" :
         {
        "x" : 250,
        "y" : 250,
        "font-size" :  18,
        "text-anchor" : "middle"
         }
     } ]
    } ]
}</sub></code></pre></td><td>[[images/tag_ex.png]]</td></tr>
<tr><td><b>Produced SVG file</b></td></tr>
<tr><td rowspan="10">
<pre><code><sub>
<svg width="500" height="500" xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">

<title>MyTagDemo</title>

<defs>
   <style type="text/css"><![CDATA[ ]]></style>
 </defs>

 <g>

<g id="view1">

<rect fill="yellow" height="200" style="stroke:black" width="200" x="150" y="150"/>
 <text font-size="18" style="text-anchor:middle" x="250" y="250">Hello world</text>

 </g>

</g>

</svg>
</sub></code><//pre></td></tr>

</table>

