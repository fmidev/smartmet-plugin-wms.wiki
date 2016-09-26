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

### Dali Request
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


<pre><code>![Lämpötila](file:///home/daniel/Desktop/xx.png)
</code></pre>
The request query starts with a “service location?” (here
http://data.fmi.fi/dali), and is followed by one or more parameters
given as name-value pairs separated by the ampersand (&)
character. The format of the parameters is similar to that of HTTP GET
request.