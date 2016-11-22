# Tutorial

This tutorial explains how to generate various image products using SmartMet Server WMS plugin. The tutorial assumes that we have set up the following:

* A data producer configured and some data provided to  [SmartMet Server Querydata Engine]( https://github.com/fmidev/smartmet-engine-querydata/wiki/Smartmet-engine-querydata#configuration). One can verify data existence and necessary parameter information by using [SmartMet Server Admin Plugin](https://github.com/fmidev/smartmet-plugin-admin/wiki/Smartmet-plugin-admin). An example query  could look like (assuming the server is running in localhost's port 8088):

http://localhost:8088/admin?what=qengine&format=json

```
[
   {
      "MinTime" : "1985-01-01 12:00:00",
      "Parameters" : "Temperature",
      "MaxTime" : "1985-01-02 12:00:00",
      "RI" : 30,
      "Projection" : "latlon:-180,-90,179,90",
      "Path" : "/smartmet/data/ecmwf_test/2016-11-07T11:55:37_era15.sqd",
      "Aliases" : null,
      "OriginTime" : "1985-01-01 12:00:00",
      "Producer" : "ecmwf_test"
   }
]

```

## Plugin configuration

The WMS configuration root directory is defined in the plugin configuration. The WMS related parts are particularly
```
wms:
{
   url          = "/wms";
   root         = "/etc/smartmet/wms";

   versions     = "1.3.0";
   mapformats   = "image/svg+xml,image/png";
};

```
In `wms` block we define that SmartMet Server responds WMS queries at endpoint `/wms`. It also defines the root directory for WMS configuration at `/etc/smartmet/wms`. The directory structure is discussed at 

The WMS plugin uses extensive caching which is defined in `cache` block:
```
cache =
{
  memory_bytes            = 4294967296L; # 4 GB
  filesystem_bytes        = 2147483648L; # 2 GB
  directory               = "/var/smartmet/imagecache";
};

The example cache uses 4 GB of system memory and 2 GB of file cache at `/var/smartmet/imagecache`.

```

## Configuration directory structure

The configuration directory tree looks like the following with one configured parameter layerB:

```
.
└── customers
    └── ecmwf
        ├── layers
        │   └── era15
        │       └── temperature
        │           └── isobands
        │               ├── Temperature.css
        │               └── Temperature.json
        ├── markers
        ├── patterns
        ├── products
        │   └── era15
        │       └── temperature.json
        └── symbols
```
