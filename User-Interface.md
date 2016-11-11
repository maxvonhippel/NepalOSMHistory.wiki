The principal GUI of the app contains 3 components:
* Map
* Chart
* Cards

**The Map** is a custom implementation of the PruneCluster Leaflet.js map for OSM data.  It is built on the [GeoJSON example](https://github.com/SINTEF-9012/PruneCluster/tree/master/examples/json%20example) in the PruneCluster repository.  The Map streams GeoJSON over php from the Server in a similar way to how YouTube or Netflix stream video, which is why the page can load so quickly even as it is constantly updating.  

As you zoom in and out on the Map or search for users or places with the search engine, the filters and bounding box in the rest of the website update accordingly.  So if you zoom in on Kathmandu, the Cards around will update to show the information specific to Kathmandu (except for the clearly marked Nepal card, which always gives a broad overview).

**The Chart** is a timeline chart with range sliders for focus highlighting.  The X-axis is time, and the Y-axis represents "number of features mapped".  It is day-accurate.  There are two lines on the chart: New Features, and Edits.  New Features illustrates the quantity of new nodes, relations, and ways added to the map every day, and Edits represents the quantity of existing nodes, relations, and ways edited every day.  In other words, if a Feature as a Version > 1, it's considered an "Edit", but otherwise it's a "New Feature."  

As you slide the two range sliders on the chart, you change the date-range being viewed, and the Map updates accordingly, so only items which were created or edited *during the selected time range* are shown.  In other words, the map does *not* show everything visible during a period of time.  It shows everything created or edited during a period of time.  The idea is to represent mapping activity over time, *not* to give a snapshot of OSM at any given moment.  There are other tools that do that, such as [OSMA](http://osm-analytics.org).

**The Cards** show leaderboards and basic stats on the mapping in a given bounding box and period of time with given filters.  The box is chosen by the zoom on the map, the filters by the search in the map, and the time range by the range selected in the chart.
