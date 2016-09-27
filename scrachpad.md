<b>3.1.4.11 TagLayer</b>

The tag layer can be used in order to add different kinds of SVG elements such as lines, rectangles, circles, text, etc. in  the view. The table below contains a simple example about the usage of the tag layer.


The table below shows a simple example  on implementing  the tag layer.

<table>
<tr>
<th>Product configuration file </th>
<th> Produced image layer</th>
<tr><td rowspan="60">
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
<tr><td rowspan="40">
<pre><code><sub><sub>
&lt;svg width="500" height="500" xmlns="http://www.w3.org/2000/svg"
&nbsp;&nbsp;&nbsp; xmlns:xlink="http://www.w3.org/1999/xlink"&gt;

&lt;title&gt;MyTagDemo&lt;/title&gt;

&lt;defs&gt;
&nbsp;&nbsp;&nbsp;&lt;style type="text/css"&lt;&gt;![CDATA[ ]]&gt;&lt;/style&gt;
&lt;/defs&gt;

&lt;g&gt;
&lt;g id="view1"&gt;

&lt;rect fill="yellow" height="200" style="stroke:black" width="200" x="150" y="150"/&gt;
&lt;text font-size="18" style="text-anchor:middle" x="250" y="250"&gt;Hello world&lt;/text&gt;

&lt;/g&gt;

&lt;/g&gt;


&lt;/svg&gt;

</sub></sub></code></pre>
</td></tr>
</table>

