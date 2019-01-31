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
    - **MODIS Collection 6** [TODO: more](http://modis-fire.umd.edu/af.html) [TODO: or](https://earthdata.nasa.gov/what-is-new-collection-6-modis-active-fire-data)
      - from `11 November 2000`
      - 1km pixel - flagged as containing one or more fires
    - **VIIRS 375m** [TODO: more](https://earthdata.nasa.gov/earth-observation-data/near-real-time/firms/viirs-i-band-active-fire-data)
      - from: `20 January 2012`
      - 375 m
      - problems: [TODO: night time fire could be false positive](https://landweb.modaps.eosdis.nasa.gov/cgi-bin/NPP_QA/displayCase.cgi?esdt=NPP_AF&caseNum=PM_NPP_VAFIP_18215&caseLocation=cases_data)
      
- ? smoke NASA images

## Other
- fire user's data

# Close data, but maybe we can use them
- smoke (https://www.purpleair.com)
