Table of Contents
=================


  * [Scratchpad](#scratchpad)
    * [Smartmet plugin WMS (Dali &amp; WMS)](#-smartmet-plugin-wms-dali--wms)
      * [Dali Request](#dali-request)
      * [Customer and product](#-customer-and-product)
    * [Producer Definition](#-producer-definition)
      * [Product Configuration](#product-configuration)

# Scratchpad
<h2> Smartmet plugin WMS (Dali & WMS)</h2>
 

A Web Map Service (WMS) is a standard protocol developed by the <a
href="http://www.opengeospatial.org">Open Geospatial Consortium</a>
for serving georeferenced map images which a map server generates
using data from a Geographical Information System (GIS) database over
the Internet.


The WMS/Dali plugin offers a convenient way to fetch the
meteorological, climatological and geographical images over the Web
using the HTTP protocol. These images can be delivered in several
formats such as Scalable Vector Graphics(SVG), Portable Network
Graphics(PNG), etc. The WMS/Dali plugin fetches the image data from
the Smartmet Server engines such as QEngine, ObsEngine, GeoEngine,
etc.

The Dali plugin implements the Web Map Server (WMS) interface
specified by Open Geospatial Consortium, Inc. In addition, it has own
native HTTP interface that enables more advanced requests than the WMS
interface. The usage of the WMS interfaces is described in the <a
href="http://www.opengeospatial.org/standards/wms"> Web Map Server
specification</a>.  In this document we concentrate on  describing the
usage of the native interface.

 <h3>Dali Request</h3>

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

![](images/lampotila.png)


The request query starts with a “service location?” (here
http://data.fmi.fi/dali), and is followed by one or more parameters
given as name-value pairs separated by the ampersand (&)
character. The format of the parameters is similar to that of HTTP GET
request.

If the request processing fails for some reason then the Dali plugin
returns an HTTP error message such as “Bad Request”, “Wrong
parameters”, etc.  to the client.

<h3> Customer and product</h3>


When requesting an image from the Dali plugin we are actually requesting a product defined for a certain customer. The customer is defined by the "customer" parameter in the HTTP request. Usually the value of this parameter refers to a directory where the product configuration files of the current customer are stored.

A product  consists of one or multiple views which are merged into single image. The figure below shows a product called "scandinaviamosaic", which contains four different views (temperature, cloudiness, rain amount, moisture).


![](images/scandinaviamosaic.png)


A product can contain several views that are merged together into a single image / product. A view can contain several graphical layers that are merged together into a single view. The figure below shows how four different layers are merged into a  single view. 


![](images/four_to_one.png)


The requested product is defined by the "product" parameter in the HTTP request. Usually the value of this parameter refers to a product file stored into the customer product directory.


<h2> Producer Definition</h2>

<h3>Product Configuration</h3>

