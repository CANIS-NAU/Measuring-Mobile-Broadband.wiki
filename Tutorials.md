This is where we keep track of tutorials and other helpful info for understanding and getting started with models, software, etc. 

# Kriging Tutorials
TODO

# ArcGIS Tutorials

## For ArcGIS Pro

### An ArcGIS Online account is required, file a ticket with ITS to have them create the account, then after logging in click your name in the top right, `Manage Portals>Licensing>Configure your licensing options` and enable the required extensions. Then restart ArcGIS Pro and they will be enabled. 


## For ArcGIS Classic
### To enable the Geostatistical Analyst extension in ArcMap, go to `Customize>Extensions` and enable it with the check box. Then add it to the main toolbar by right clicking in empty space and clicking the entry for Geostatistical Analyst

ArcGIS has an extensive collection of tutorials for their Geostatistical Analyst extension.  
The 
[landing page](https://desktop.arcgis.com/en/arcmap/latest/extensions/geostatistical-analyst/what-is-geostatistics-.htm)
for this extension's documentation offers a high level overview of what geostatistics is used for, and is immediately followed by a high level overview of the 
[workflow](https://desktop.arcgis.com/en/arcmap/latest/extensions/geostatistical-analyst/the-geostatistical-workflow.htm) 
and a primer to some of the most relevant
[vocabulary](https://desktop.arcgis.com/en/arcmap/latest/extensions/geostatistical-analyst/essential-vocabulary-for-geostatistical-analyst.htm).

Our work utilizes 
[Kriging](https://desktop.arcgis.com/en/arcmap/latest/extensions/geostatistical-analyst/kriging-in-geostatistical-analyst.htm), 
specifically 
[Empirical Bayesian Kriging](https://desktop.arcgis.com/en/arcmap/latest/extensions/geostatistical-analyst/what-is-empirical-bayesian-kriging-.htm),
which is a modification of Kriging that has advantages in modeling predictions of non-stationary data and requires less manual tweaking of parameters. 

## Free textbook

Esri have released their textbook 
[Spatial Statistical Data Analysis for GIS Users](https://community.esri.com/t5/arcgis-geostatistical-analyst/quot-spatial-statistical-data-analysis-for-gis-users-quot/td-p/394418)
for free, along with its data sets, providing a deep and applied explanation of geostatistical methods. However, this book does not cover Empirical Bayesian Kriging, as it is a newer method. Of course EBK can still be applied to the data sets to see if it provides better results.