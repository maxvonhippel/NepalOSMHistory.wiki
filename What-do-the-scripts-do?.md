###[BoundaryCanvas.js](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/BoundaryCanvas.js)

This script makes the map only show stuff inside Nepal.

###cards.js

This script updates all the cards in the UI based off of json objects and logs errors to the console.

###dygraph-combined.js

This is the script that makes dygraphs work.

###fillmap.js

This is the script that empties and fills the map.  Filtering and requesting data happens elsewhere.

###getdata.js

This is the script that executes all of the requests to the server for data.  Except for the csv for the dygraph, which just works magically and we don't question.

###global-debug.js

This is literally just a single boolean which I use when I want to try out a new feature without bothering to make an entire git branch and without endangering the existing code.

###All the jQuery scripts.

Pretty self-explanatory.

###jsonclustermap.js

This script handles the following:

1. Set up the map
2. Initialize important filtering variables
3. Get the nepal border
4. Add attribution to the map
5. Handle map movement/panning/zooming
6. Request data upon said movement/panning/zooming
7. Make the search box work
8. Tell *getdata* to get data
9. Handle matches in the user search

###leaflet-google.js & leaflet.js

We need these for leaflet.js to work.  Which is our map library.

###mapcontrolchart.js

This script handles the following:

1. Let the user switch between lite and full version(s)
2. And make the web-app respond accordingly
3. Populate the dygraph chart with data
4. Set up the dygraph callbacks (click, zoom, etc.)
5. Wait until the web page has loaded to execute steps 1 - 4, plus triggering data requests in **getdata** for the **cards**

###papaparse.min.js

This is the Papa Parse library, which we use to read CSV and JSON.

###PruneCluster.js.map

This is part of the Prune Cluster library, which we use for clustering on the map.

###updateui.js

This script handles the following:

1. Initialize markers and lite_markers
2. Handle all the code that needs to be executed whenever the date range changes in the dygraph chart
3. ... Including calculating leaderboards for nodes mapping in the bounding box and time range