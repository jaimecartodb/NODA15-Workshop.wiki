Welcome to the NODA15-Workshop wiki!

(First of all, create a CartoDB account here: https://cartodb.com/signup)


What we will be doing today.

# Part 1 - CartoDB Presentation

* Where it all began.

* Where it all began.

* The CartoDB Editor / Platform

* Some cool examples




# Part 2 - Getting Started


You can create your free account here: [https://cartodb.com/signup](https://cartodb.com/signup)

## Creating our first map: Most populated places

* Add a basemap
* Georeference
* Filter (table view) with Pop Max
* Add another filter (addmin cap 0-1)
* Category map
* Add some shapes (adm0cap) to capitals
* Create a visualization
* Publish it


## Uploading our own data
US Counties: http://acdmy.org/d/counties.zip

* Create a coropleth
* Create a bubble map
* Infowindows
* Legends
* Perform a simple query

````SELECT * FROM us_counties where pop_sqkm > 30````


### A couple of tricks

* map versions
* Limiting a visualization to a single zoom
* Publishing datasets
* get simple url


# Part 3 - Playing with layers

Download this two datasets:
https://www.dropbox.com/sh/u0mqakfleccyodt/AAAc8gJc5cHIVfodvhAApwW7a?dl=0

Once uploaded and visualized, let's try to put them together!

Apply everything learned until now.

Use some CartoCSS!


# For you to play at hoome!
Part 4 - Mapping the invisible
Download **US Drought Monitor Data**
http://droughtmonitor.unl.edu/MapsAndData/GISData.aspx

2015-01-27 SHP

tablename becomes, ````usdm_20150127````. let's rename it to ````usdm_january_2015````

Let's find the proportion of California covered by D5 drought.

http://droughtmonitor.unl.edu/AboutUs/ClassificationScheme.aspx

### Filter our States

First, upload the statesp020 file from here: https://www.dropbox.com/sh/u0mqakfleccyodt/AAAc8gJc5cHIVfodvhAApwW7a?dl=0


````SELECT * FROM statesp020 LIMIT 1````

````SELECT * FROM statesp020 WHERE cartodb_id = 1729````

````SELECT * FROM statesp020 WHERE state = 'California'````

````SELECT * FROM statesp020 WHERE state = 'California' LIMIT 1````

Eeek, this dataset has a row for every polygon in California! So, let's create a dataset where we merge each state into a single row.

````SELECT ST_Union(ST_MakeValid(the_geom)) the_geom, state FROM statesp020  GROUP BY state````

Call it **us_states**

### Intersection

http://en.wikipedia.org/wiki/Portland,_Oregon

````SELECT * FROM us_states WHERE ST_Intersects(the_geom, CDB_LatLng(45.52, -122.681944))````


### Measurements

````SELECT ST_Area(the_geom) FROM us_states WHERE state='California'````

The result is a meaningless unit of measurement here

````SELECT (ST_Area(the_geom::geography)/1000000)::int FROM us_states WHERE state='California'````

Store the result for later

Create a new column in us_states called, area_sqkm. Now run,

````UPDATE us_states SET area_sqkm = (ST_Area(the_geom::geography)/1000000)::int````