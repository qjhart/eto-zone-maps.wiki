Below are some initial questions about a new ETo Zone Map for California.

## Methodology

Are we planning on an expert driven methodology, or do we want to use a more machine oriented classification scheme.  In the the case of the later, do we want to base that on Spatial CIMIS pixels, or some other geographical feature?

What sort of classifications are appropriate.  Previously, we did one simple Maximum Likelyhood classification on the Spatial CIMIS pixels using monthly averages of ETo, Tmin, and Tmax as our variables.

## Input Data

What input data should we consider using ?
- Anything beside the CIMIS and Cal-SIMETAW data? 

There are a number of additional data layers that we could to incorporate for consideration.  Some examples include:

- Precipitation
- Elevation 
- Input Solar Radiation

## Final data

The original ETO Zone maps included a short description of the regions, and then typical monthly values for ETo.  Do we want to add additional information for our final product? 

## Cartographic information

I am working under the assumption, that we will use California Albers WGS84 (EPSG:3310) coordinate system as our final product.  

The input CIMIS data is quite coarse, we need to decide on what the final map scale we will use.  If  this scale is particularly large, we need to understand how we will go about deriving the boundaries in that case.

## Boundaries

There are a number of other hydrologic boundaries available within California.  We could consider using some of these existing layers for our purposes, and share the same regions.  Some examples of this include DWRs [Detailed Analysis Units](https://github.com/ucd-cws/dwr-dau), and the USGS Hydrologic Units 

Also, do we want our boundaries to end at the state, or should we let them extend into our neighboring states where physically similar.

## Correction Factor for Hargraves/ Samani (CFHS)

In some previous work, we created some correlation factors between (mostly CIMIS derived) to the CIMIS (Penmen-Monteith [PM]) calculation.  Do we want to include any pointers for that in our maps?   We have some [additional information](https://docs.google.com/document/d/1JqXsUYwZFtRI0eSRIBnVyOOlvf3-OyaiFWPArhOp5Ng/edit?usp=sharing&authkey=CNGEhI8D) that was created from the Cal-SIMETAW project.
