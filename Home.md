Introduction
============

This document provides details of the programming code used for the analysis with the hope that it will re-used and improved by others. This code is released under the creative commons non-commercial licence.

How to use this document
------------------------

This document provides the script used for the analysis along with comments and explanations. Relevant references and notes on procedures used are provided for some routines which are not self evident. Additionally the document provides:

-   References to the modules and libraries used.

-   Citations of relevant papers and packages as superscript numerals in brackets.

-   Explanations of algorithms and analysis.

Each section of this document is named after the R scripts used. Please note that we have used other software in conjunction with R , including but not only GRASS , GDAL and Quantum GIS . Also note, all the processing was done on Linux and the script may not work as expected on other operating systems. In some cases, a single “chunk” of code or script file has been broken down into sub-units for the sake of explanation.

LANDSAT 7 Analysis
================

The R scripts provided in the sub-folder "LANDSAT" are for three main steps in the analysis done on LANDSAT7 images.

1.  Pre-processing of the data to ensure geometric and radiometric consistency and removal of cloud and atmospheric effects.

2.  Derivation of layers required for the three major services, namely habitat, carbon and hydraulic.

3.  Statistical tests to determine the trend of these services from 1999 to 2013.

Pre-processing
--------------

The following steps are followed in this routine:

-  [Control the sub-routines](https://github.com/feralindia/CEPF_monitoring/blob/master/LANDSAT7/ControlScript.R)

-   [Load libraries] (https://github.com/feralindia/CEPF_monitoring/blob/master/LANDSAT7/LoadLibs.R)

-   [Define functions](https://github.com/feralindia/CEPF_monitoring/blob/master/LANDSAT7/LoadFuncts.R)

-   [Check Images](https://github.com/feralindia/CEPF_monitoring/blob/master/LANDSAT7/chekimgs.R)

-   [Select Images for Processing](https://github.com/feralindia/CEPF_monitoring/blob/master/LANDSAT7/selimgs.R)

### [Correction for LANDSAT 7](https://github.com/feralindia/CEPF_monitoring/blob/master/LANDSAT7/lscorr.R)

This section covers the radiometric corrections including cloud masking of LANDSAT 7 (LS7), image normalisation using the dark object subtraction (DOS4) algorithm as well as procedures for gap filling. These procedures are performed using GRASS and GDAL modules. Note that all images used for the analysis are level one terrain corrected which means that “the end result is a geometrically rectified product free from distortions related to the sensor (e.g. jitter, view angle effects), satellite (e.g. attitude deviations from nominal), and Earth (e.g. rotation, curvature, relief).”

Routine for filling scan line correction gaps

The failure of the Scan Line Corrector (SLC) on May 31, 2003[ http://landsat.usgs.gov/products\_slcoffbackground.php]( http://landsat.usgs.gov/products_slcoffbackground.php) led to a wedge shaped area appearing on the image edge leading to the loss of about 22% of the total pixels per scene. Since then, there has been a flood of literature devoted to methods and algorithms which can be used for removing SLC stripes from images. These methods fall in two basic categories, statistical approaches which utilise an analysis of time series and a simpler, neighbourhood approach wherein values in gaps are filled in from values of edge pixels using different interpolation techniques. We use an approach provided by the gdal\_fillnodata.py2 package which uses a four directional conic search and an inverse distance weighting to interpolate values from neighbouring edge pixels of gaps described by a MASK file. The advantages of this technique are lower processing costs, its disvantages lie in the assumption that neighbouring pixels will have similar values. This assumption results in smudging of abrupt changes in the landscape, such as river courses. Our reasons for using the gdal\_fillnodata approach for the LANDSAT images were twofold:

1.  The number of images we had per tile in a given year and season were often limited making statistical approaches unusable.

2.  The processing required to run the statistical approaches were too high given the volume of images to process.

Deriving Raster Indices
-----------------------

We used a number of indices, either as intermediate steps or as the final stage of the imagery analysis. This included normalised difference vegetation index (NDVI) for which maximum and median values were derived for the post monsoon season where we expected NDVIs to be the highest in the year. Other derived products were:

-   NDVI per scene

-   Maximum NDVI

-   Median NDVI

-   Calculate Emissivity

-   Calculation for land surface temperature

Average calculations for land surface temperature

### Calculation of Temperature Vegetation Dryness Index

The TVDI is an index based on NDVI and land surface temperatures and has been shown to be a good proxy for plant available soil moisture. It is an index of the ’*w*’ parameter of the Zhang, Walker and Dawes equation used to derive the blue and green water budget for a given catchment.

The TVDI routine can be run independently of the Con- trolScript.R. This routine com- piles the data required for the actual derivation of TVDIs. That requires the calculation of max- imum land surface temperatures for each value of NDVI across the Western Ghats and the min- imum temperature for that year. From Sandholt et al., 2002 (17) : TVDI = T S − T S min a + bNDV I − T S where min T S mn Minimum surface temper- ature in the region containing the “wet” edge. T S Observed surface temperat- ure at the given pixel. NDV I Observed normalised difference vegetation index. a, b Intercept and slope defining from the linear fit to the equation T S max = a + bNDV I where T S max is the maximum surface temperature for a given NDVI. The parameters a and b were derived from the entire western ghats which represents the full range of values of soil moisture from wet to dry.

 Statistical Analysis
----------------------------------------------------------------

Analysis of MODIS data
======================

### Functions

This script returns the intercept and slope of a DLM single covariate.



This script returns the intercept and slope of a DLM with two covariates.

Example of using the function: In this example Y is vegetation response for period 2002-2013. Columns represent months and each rows represent a pixel, explanatory variables used are rainfall and temperature.

The first set of columns store the intercepts, number of columns depends on the length (or timeperiod) of the dataset. The next set of columns stores the slopes of the first covariate and so on.

Import data
-----------

This shell script requires the MODIS re-projection tool (MRT)[1] to be installed and a .prm file. The .prm file contains the required projection details, input and output file names in the prm file are ignored.

This shell script runs a batch job on locally downloaded MODIS files in Hierarchical Data Format (HDF) files and WGS84 Lat Long (EPSG: 4326) projection to TIFF format UTM 43 projected files (EPSG:32643). The input and out- put file names in the prm file are ignored during batch-processing. It runs a loop which collects all MODIS HDF fie names for a given date and writes these to a text file. It then calls MRT to mosaic and output them as HDF files. The values for project parameters are derived from the prm-file that was obtained using ModisTool. Input and output are specified using the -i and -o options. It then renames the files using existing names. For example, the default file name for the MOD16 (ET) product will be MOD16A2.A2000M09.h24v07.105.201312104225 .ET_1km.tif. This will be renamed to A2013M11h24v07ET_1km.tif, after selecting 9th to 16th char- acters, 18th to 23rd characters and 43rd to the last character and combining them.



Pre-processing
--------------

 

Analysis
--------

This section calls scripts to analyse each tile. Depending on the computer capability decide how many tile will be processed. The analysis can be time consuming and will require a minimum of 24 gb RAM. You can distribute the computing by copying the data and relevent script and run them individually on different computers. You can also run multiple instances of R to process individual tiles if you have a high end desktop, to do so un-comment the last line in each of the source files.

h25v07 was a large tile and needed a high end desktop to process the entire tile. To make processing faster and easier we preprocessed and analysed the tile in 4 chunks. This allowed us to run the analysis on regular desktops and we could run the analysis parallely on 2 or more desktops.

[1] <https://lpdaac.usgs.gov/tools/modis_reprojection_tool>

Bibliography 
============

[1] Bengtsson, H., 2014. R.utils: Various programming utilities. R package version 1.29.8. URL http://CRAN.R-project.org/package=R.utils 

[2] Bivand, R., 2014. spgrass6: Interface between GRASS 6 and R. R package version 0.8-6. URL http://CRAN.R-project.org/package=spgrass6 

[3] Bronaugh, D., Consortium, A. W. f. t. P. C. I., 2013. zyp: Zhang + Yue-Pilon trends package. R package version 0.10-1. URL http://CRAN.R-project.org/package=zyp 

[4] Chander, G., Markham, B. L., Helder, D. L., 2009. Summary of current radiometric calibration coefficients for Landsat MSS, TM, ETM+, and EO-1 ALI sensors. Remote sensing of environment 113 (5), 893–903. URL http://www.sciencedirect.com/science/article/pii/S0034425709000169 

[5] E. Jorge Tizado, Nov. 2011. i.landsat.acca. 

[6] E. Jorge Tizado, Oct. 2013. i.landsat.toar. 

[7] GDAL Development Team, 2015. GDAL - Geospatial Data Abstraction Library, Version x.x.x. Open Source Geospatial Foundation. URL http://www.gdal.org 

[8] GRASS Development Team, 2015. Geographic Resources Analysis Support System (GRASS GIS) Soft- ware version 7. Open Source Geospatial Foundation. URL http://grass.osgeo.org 

[9] Greenberg, J. A., 2014. spatial.tools: R functions for working with spatial data. R package version 1.4.8. URL http://CRAN.R-project.org/package=spatial.tools 

[10] Hijmans, R. J., 2014. raster: raster: Geographic data analysis and modeling. R package version 2.2-31. URL http://CRAN.R-project.org/package=raster 

[11] Irish, R. R., Barker, J. L., Goward, S. N., Arvidson, T., 2006. Characterization of the Landsat-7 ETM+ automated cloud-cover assessment (ACCA) algorithm. Photogrammetric Engineering & Remote Sensing 72 (10), 1179–1188. URL http://essential.metapress.com/index/A4G0927Q78254713.pdf 

[12] NASA Landsat Program, 2014. LANDSAT 7 ETM+. L1T. URL www.landcover.org 

[13] Neteler, M., Mitasova, H., 2008. Open Source GIS: a GRASS GIS Approach. Springer, New York. 

[14] QGIS Development Team, 2015. QGIS Geographic Information System. Open Source Geospatial Founda- tion. URL http://qgis.osgeo.org 

[15] R Core Team, 2015. R: A Language and Environment for Statistical Computing. R Foundation for Statist- ical Computing, Vienna, Austria. URL http://www.R-project.org/ 

[16] Reymondin, L., Jarvis, A., Perez-Uribe, A., Touval, J., Argote, K., Rebetez, J., Guevara, E., Mulligan, M., 2010. A methodology for near real-time monitoring of habitat change at continental scales using MODIS- NDVI and TRMM, 2010. Artículo en Revisión en Remote Sensing of Enviroment Journal. 

[17] Sandholt, I., Rasmussen, K., Andersen, J., 2002. A simple interpretation of the surface temperature/ve- getation index space for assessment of surface moisture status. Remote Sensing of environment 79 (2),50 URL http://www.sciencedirect.com/science/article/pii/S0034425701002747 

[18] Son, N. T., Chen, C. F., Chen, C. R., Chang, L. Y., Minh, V. Q., Aug. 2012. Monitoring agricultural drought in the Lower Mekong Basin using MODIS NDVI and land surface temperature data. Interna- tional Journal of Applied Earth Observation and Geoinformation 18, 417–427. URL http://www.sciencedirect.com/science/article/pii/S030324341200058X 

[19] Song, C., Woodcock, C. E., Seto, K. C., Lenney, M. P., Macomber, S. A., 2001. Classification and change detection using Landsat TM data: when and how to correct atmospheric effects? Remote sensing of environment 75 (2), 230–244. URL http://www.sciencedirect.com/science/article/pii/S0034425700001693 

[20] Weng, Q., Lu, D., Schubring, J., 2004. Estimation of land surface temperature–vegetation abundance relationship for urban heat island studies. Remote sensing of Environment 89 (4), 467–483. URL http://www.sciencedirect.com/science/article/pii/S0034425703003390 

[21]  Wickham, H., 2012. stringr: Make it easier to work with strings. R package version 0.6.2. URL http://CRAN.R-project.org/package=stringr 

[22]  Williams, D., 2009. Landsat 7 science data users handbook. National Aeronautics and Space Administra- tion, 186. 

[23]  Wuertz, D., Chalabi, Y., Byers, M. M. w. c. f. J. W., others, 2013. timeDate: Rmetrics - Chronological and Calendar Objects. R package version 3010.98. URL http://CRAN.R-project.org/package=timeDate 

[24]  Zeileis, A., Grothendieck, G., 2005. zoo: S3 Infrastructure for Regular and Irregular Time Series. Journal of Statistical Software 14 (6), 1–27. URL http://www.jstatsoft.org/v14/i06/ 

[25]  Zhang, L., Walker, G. R., Dawes, W. R., 2002. Water balance modelling: concepts and applications. ACIAR MONOGRAPH SERIES 84, 31–47. URL http://www.cossa.csiro.au/aciar/book/PDF/Monograph_84_Chapter_01.pdf

