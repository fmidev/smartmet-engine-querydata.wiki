#Introduction

In the Smartmet Server, the engines provide shared access to the data
and the plugins provide APIs based on the services provided by the
engines.

The querydata engine referred to as QEngine povides access to the grid
data. QEngine supports the QueryData format for data, but it has ready
tools to convert the data in GRIB, NetCDFand HDF format to QueryData.

QEngine memory-maps the data from NFS. It supports both spatial and
temporal interpolation and nearest point selection. The used method
depends on the parameter. QEngine selects the best data source for the
requested region.

QEngine Post-processing capabilities. It can correct the data based on
accurate DEM (up to 30 meter resolution) and also based on land/water
information.  Correlation done to temperature is based on the
difference between model and real taking into account of the following
factors, namely, topography, land/water information, used to give more
weight on corresponding grid points in interpolation. QEngine can
calculate derivative parameters such as FeelsLike, sunset, day length,
etc.