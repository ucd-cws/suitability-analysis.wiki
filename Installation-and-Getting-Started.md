# Installation
This software is primarily developed for Windows systems since it relies on the ArcGIS-specific arcpy package.

## Third Party Packages
To start with, you will need either ArcGIS Pro (1.1 or up tested, with Python 3.4) or ArcGIS 10.3 (with Python 2.7) or up. Development is occurring on ArcGIS Pro.
### ArcGIS Pro Specific Settings
* Make sure to install the external Python package for ArcGIS Pro
* If you don't have it already, the server will need to have Visual Studio 2010 Express installed. This can be obtained from [here](http://download.microsoft.com/download/1/E/5/1E5F1C0A-0D5B-426A-A603-1798B951DDAE/VS2010Express1.iso). This is required in order to compile GDAL upon installation

### ArcGIS 10.3 Specific Settings
* You will need to install [Visual Studio 2008 Express](http://download.microsoft.com/download/8/B/5/8B5804AD-4990-40D0-A6AA-CE894CBBB3DC/VS2008ExpressENUX1397868.iso) in order to compile GDAL.

### GDAL
Follow [these instructions for installing GDAL](https://pythongisandstuff.wordpress.com/2011/07/07/installing-gdal-and-ogr-for-python-on-windows/) on Windows. Install the Core GDAL bindings for Python 3.4 (Visual Studio 2010), the Python Bindings, and the File Geodatabase support.

## Setting up your Python environment
Install all packages into your Python environment listen in requirements.txt