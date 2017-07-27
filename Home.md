# Welcome to the LRMSpectralProfiler wiki!

### This is the user document for using the QGIS plugin Spectral Profiler

Running with QGIS Desktop 2.18.7 

### Must have pandas library installed in the OSGEO4W window (SpectralProfiler needs this to run)
(may not need to do this)
Run OSGeo4W shell as administrator
> pip install pandas

if don't have pip :
> python -m install pandas

### Folder location of this plugin :
C:\Users\lrmayer\.qgis2\python\plugins\SpectralProfiler

### To avoid tkinter error when plotting the sp data :
Edit C:\OSGeo4W64\apps\Python27\Lib\site-packages\matplotlib\mpl-data\matplotlibrc
1. Change the backend to Qt4Aagg (backend      : Qt4Agg)
2. Choose the PyQt4 bindings (backend.qt4 : PyQt4   )


### Add .cub raster data (to view moon surface) :
QGIS > Layer > Add Layer > Raster Layer > choose a .cub file

My .cub files are in :
C:\Users\lrmayer\Documents\Mayer\QGIS_Plugin\SpectraViewerSampleData\mi\*.cub

### Plotting Instructions

To set the continuum correction method :
In dock widget > in Continuum Correction box > Left Click down arrow to change between Linear, Regression, Polynomial, None


To Get Band Area Ratio :




