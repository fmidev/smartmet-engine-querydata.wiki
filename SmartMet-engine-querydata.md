Table of Contents
=================

  * [Introduction](#introduction)
  * [Configuration](#configuration)

# Introduction 

In the SmartMet Server, the engines provide shared access to the data
and the plugins provide APIs based on the services provided by the
engines.

The architecture of the SmartMet Server is given in the figure below.
![](images/smartmet_server_schematic_dia.png)

The querydata engine referred to as QEngine provides access to the grid
data. QEngine supports the QueryData format for data, but it has ready
tools to convert the data in GRIB, NetCDFand HDF format to QueryData.

QEngine memory-maps the data from NFS. It supports both spatial and
temporal interpolation and nearest point selection. The used method
depends on the parameter. QEngine selects the best data source for the
requested region.

QEngine has several Post-processing capabilities. It can correct the
data based on accurate DEM (up to 30 meter resolution) and also based
on land/water information.  Correlation done to the temperature is
based on the difference between model and real taking into account of
the following factors, namely, topography, land/water information,
used to give more weight on corresponding grid points in
interpolation. QEngine can calculate derivative parameters such as
FeelsLike, sunset, day length, etc.

# Configuration

* maxthreads
<pre><code>
maxthreads = n;
</code></pre>

* producers 
<pre><code>
producers
[ 
  
        producer 1 // for example "ecmwf_world_kalman",
     	producer 2 //hirlam
	...
		
	producer n //"ecmwf_europe_probability"
]

</code></pre>

* Synchronization configuration (optional)

<pre><code>
synchro:
  {
       port            = portaddress;
       hostname        ="host"  //Hostname is optional
 };
</code></pre>

* Details of the producer

<pre><code>
// types: grid, points
// leveltypes: surface, pressure, model
// number_to_keep: Number of files to keep for a producer 
// refresh_interval: Refresh interval for a producer


producer 1:
{
        alias                   = "alias_name";
        directory               = "directory path ";
        pattern                 = ".*_ecmwf_sochi_surface\.sqd$";
        forecast                = true;
        type                    = "grid"; // type can be points also
        leveltype               = "surface";
        refresh_interval_secs   = n;
        number_to_keep          = 2;
};

producer 2:
{


	...
}

</code></pre>


