The principal GUI of the app contains 3 components:
* Map
* Chart
* Cards

**The Map** is a custom implementation of the PruneCluster Leaflet.js map for OSM data.  It is built on the [GeoJSON example](https://github.com/SINTEF-9012/PruneCluster/tree/master/examples/json%20example) in the PruneCluster repository (which I made).  The Map uses a custom JSON-CSV spec I wrote, which looks like this:

````JSON
26609018,85.35783733,27.69895344,"{[Gagravarr:2007-03-18],[Skywave:2008-01-26],[katpatuka:2008-08-19],[katpatuka:2008-09-13],""[Claudius Henrichs:2008-10-08]"",""[Claudius Henrichs:2008-10-08]"",[MichaelCollinson:2008-10-22],""[Sven L:2010-06-24]"",[PlaneMad:2010-06-29],[HolgerJeromin:2015-03-06]}"
````

In other words:

````JSON
feature_id,longitude,latitude,"{array of versions in format [user:date], comma separated}"
````  

The data is in a CSV on an Apache server.  For more, check out the [OSMHistoryServer repo](https://github.com/maxvonhippel/OSMHistoryServer).

As you zoom in and out on the Map or search for users or places with the search engine, the filters and bounding box in the rest of the website update accordingly.  So if you zoom in on Kathmandu, the Cards around will update to show the information specific to Kathmandu (except for the clearly marked Nepal card, which always gives a broad overview).

**The Chart** is a timeline chart made with [Dygraphs](http://dygraphs.com/) with range sliders for focus highlighting.  The X-axis is time, and the Y-axis represents "number of features mapped".  It is day-accurate.  There are two lines on the chart: New Features, and Edits.  New Features illustrates the quantity of new nodes, relations, and ways added to the map every day, and Edits represents the quantity of existing nodes, relations, and ways edited every day.  In other words, if a Feature as a Version > 1, it's considered an "Edit", but otherwise it's a "New Feature."  

In the full version, as you slide the two range sliders on the chart, you change the date-range being viewed, and the Map updates accordingly, so only items which were created or edited *during the selected time range* are shown.  In other words, the map does *not* show everything visible during a period of time.  It shows everything created or edited during a period of time.  The idea is to represent mapping activity over time, *not* to give a snapshot of OSM at any given moment.  There are other tools that do that, such as [OSMA](http://osm-analytics.org).

**The Cards** show leaderboards and basic stats on the mapping in a given bounding box and period of time with given filters.  The box is chosen by the zoom on the map, the filters by the search in the map, and the time range by the range selected in the chart.