# Open data
## NASA
- [Fire Information for Resource Management System (FIRMS)](https://earthdata.nasa.gov/earth-observation-data/near-real-time/firms)
  - freq: `3 hours`
  - services:
     - [interactive map](https://firms.modaps.eosdis.nasa.gov/map/)
     - [active fire data](https://firms.modaps.eosdis.nasa.gov/active_fire/#firms-shapefile)
     - [api](https://firms.modaps.eosdis.nasa.gov/web-services/)
     - [email subscribe to updates](https://firms.modaps.eosdis.nasa.gov/alerts/)
     - [archive](https://firms.modaps.eosdis.nasa.gov/download/) (usually with a 2-3 month lag)
     - [Automating NRT Downloads](https://nrt4.modaps.eosdis.nasa.gov/help/downloads)
  - data:
    - [active fire data (download)](https://earthdata.nasa.gov/earth-observation-data/near-real-time/firms/active-fire-data)
    - TODO: where to get Standard quality fire data? They have better quality - are not realtime but we can use them to train the model.
    - **MODIS Collection 6** [TODO: more](http://modis-fire.umd.edu/af.html) [TODO: or](https://earthdata.nasa.gov/what-is-new-collection-6-modis-active-fire-data)
      - from `11 November 2000`
      - 1km pixel - flagged as containing one or more fires
    - **VIIRS 375m** [TODO: more](https://earthdata.nasa.gov/earth-observation-data/near-real-time/firms/viirs-i-band-active-fire-data)
      - from: `20 January 2012`
      - 375 m
    - known problems: 
      - [TODO: night time fire could be false positive](https://landweb.modaps.eosdis.nasa.gov/cgi-bin/NPP_QA/displayCase.cgi?esdt=NPP_AF&caseNum=PM_NPP_VAFIP_18215&caseLocation=cases_data)
      - error in the reported fire location
      > Most of the time, the additional error introduced in the reported Fire location is small (< 100 m), but in some situations this position error may be large (several kilometers). In particular, the larger errors may occur after spacecraft maneuvers and during space weather events. The NRT Fire location accuracy is also degraded for MODIS/Terra and VIIRS/Suomi-NPP after spacecraft maneuvers, but the time period is typically shorter (< 2 hours for MODIS/Terra and VIIRS/Suomi-NPP vs. up to 12 hours for MODIS/Aqua). 
    
      
- ? smoke NASA images
- ? [publiclab](https://publiclab.org/)

## Other
- fire user's data

# Close data, but maybe we can use them
- smoke (https://www.purpleair.com)

# Features
- [NDVI (Normalized difference vegetation index)](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index)