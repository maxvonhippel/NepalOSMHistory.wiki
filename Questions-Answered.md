Building this project required answering a huge amount of questions.  Here is a list of questions, and instructions for where in the code to find the answers.

###`[Error] XMLHttpRequest cannot load http://139.59.37.112:8080/jsonselection/1970-1-1,2016-12-13/81.38671875000001/26.07652055985697/89.85717773437501/31.071755902820133//. Origin http://139.59.37.112 is not allowed by Access-Control-Allow-Origin.`

This is a **LIE**.  What's actually happening has nothing to do with CORS - it's just that the server is down.  

````BASH
# navigate to your server
ssh root@some server ip
# go into your OSMHistoryServer directory
cd OSMHistoryServer
# start up the virtualenv
source venv/bin/activate
# kill anything currently running on 8080
fuser -n tcp -k 8080
# make sure your code is up to date
git pull
# navigate to your website
# this could be somewhere else, like /var/www/html/NepalOSMHistory
# wherever you put it on your Apache server
cd /var/www/html/dev 
# make sure it is up to date
git pull
# go back to the server repo
cd
cd OSMHistoryServer
# restart apache
sudo systemctl restart apache2
# restart the gunicorn server serving django
sudo -E gunicorn geodjango.wsgi:application --workers 3 --timeout 300 --log-level=debug -b 0.0.0.0:8080
````

###My libraries aren't working, or my data isn't loading into my chart/map/etc

More often than not these sorts of problems arose from an incorrect ordering of imports.  For example, you have to import jQuery before importing any scripts which use jQuery.  To see a well-ordered list of imports, check out [index.php](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/index.php).

````PHP
<!---- papa parse --->
<script src="js/papaparse.min.js"></script>
<!---- dygraphs --->
<script src="js/dygraph-combined.js"></script>
<!---- google charts --->
<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
<!---- cross filter --->
<script src="js/crossfilter.min.js"></script>
<!---- jquery --->
<script src="js/jquery-3.1.1.min.js"></script>
<script src="js/jquery.csv.min.js"></script>
<script src="js/jquery.ajax-cross-origin.min.js"></script>
<!---- update ui script --->
<script type="text/javascript" src="js/updateui.js"></script>
<script type="text/javascript" src="js/getdata.js"></script>
````

###My UI isn't refreshing

This could happen for any number of reasons.  One possibility is threading.  For example, are your [AJAX calls](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/getdata.js) asynchronous?  

````Javascript
function getsomething(url, callback, type) {
	$.ajax({
    	crossOrigin: true,
		url: url,
		dataType: type,
		success: function(data) {
			if (callback)
				callback(data);
			console.log("URL: ", url);
      		return data;
      	},
      	error: function() {
	      	console.log("error requesting ", url);
	      	return null;
      	}
    });
}
`````

Is your [CSV parsing](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/fillmap.js) asynchronous?  

````Javascript
Papa.parse(data, {
    download: false, 		// downloads the file, otherwise it doesn't work
    dynamicTyping: true, 	// automatically figures out if something is a string, number, etc
    delimiter: ",", 		// explicit statement improves speed
    worker: true,			// async so the website doesn't lag
    step: function(row) { parseresponse(row.data[0]); },
    complete: function() { console.log("All done!"); },
    error: function(err, file, inputElem, reason)
    {
        console.log("error parsing map: ", err, reason);
    }
});
````

Another possibility is incorrect html usage.  A good example of correctly updating the html is in [cards.js](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/cards.js).

````Javascript
function updateNepalStatistics(cStats) {
	console.log("updating nepal stats card: ", cStats);
	$("#nepalMappers").html(numberWithCommas(cStats.Mappers));
	$("#nepalBuildings").html(numberWithCommas(cStats.Building));
	$("#nepalRoads").html(numberWithCommas(cStats.Roads));
	$("#nepalEducation").html(numberWithCommas(cStats.Education));
	$("#nepalHealth").html(numberWithCommas(cStats.Health));
}
````

###How do I parse huge amounts of data onto a Leaflet.js map?

This is a difficult question, and I don't know that I've found the perfect answer, but I think that lieu of a tile server I have the best answer currently available.  Here's a summary:

1) If your internet connection is slow, and if you have decent amounts of RAM to work with, it may work better to enable GZIP on your Apache server and then download the GZIP'd file to the client with AJAX JQUERY and parse it once it's downloaded.  If your connection is not terrible, I think streaming (which is supported by Papa Parse) is probably the best.

2) It's best to put all the markers onto the Leaflet layer *first*, and then *second* put the layer on the map.

````Javascript
// on complete
if (map.hasLayer(leafletView) == false)
    map.addLayer(leafletView);
leafletView.ProcessView();
````

3) If you have multiple points with the same lat and lon you can put them into one line with a custom JSON spec, like I do.

````JSON
# first item
26609018,85.35783733,27.69895344,"{[Gagravarr:2007-03-18],[Skywave:2008-01-26],[katpatuka:2008-08-19],[katpatuka:2008-09-13],""[Claudius Henrichs:2008-10-08]"",""[Claudius Henrichs:2008-10-08]"",[MichaelCollinson:2008-10-22],""[Sven L:2010-06-24]"",[PlaneMad:2010-06-29],[HolgerJeromin:2015-03-06]}"
# second item
29922899,83.982666182353,28.2130106294118,"{[Eratosthenes:2007-06-03],[MichaelCollinson:2008-11-05],[MichaelCollinson:2009-01-06],[MichaelCollinson:2009-01-06],""[Sven L:2009-10-27]"",[jot:2010-09-11],""[OSMF Redaction Account:2012-07-20]"",[CRCulver:2012-12-29],[prabhasp:2013-08-04],[Aleks-Berlin:2014-01-25],[三二一:2014-02-22],[Kanchanbdr:2014-09-10],[AndrewBuck:2015-04-26],[PlaneMad:2015-05-05],""[Navaladi Arichunan:2015-10-29]"",[etajin:2015-11-22],[Alisha12:2016-08-24]}"
# etc ...
`````

Then you can unpack the data in your [csv parsing](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/fillmap.js).

````Javascript
// executed on each line c of the csv data
var marker = new PruneCluster.Marker(c[2], c[1]);
marker.data.id = c[0];
// number of individual versions
w = 0;
// array of versions
var versions = [];
marker.data.versions = [];
// then iterate over the csv within
c[3].toString().replace(/["'{}]/g, "").replace(/([^:,]+):([^,]*)/g, function(noStep3, name, stamp) {
    // console.log("edit: ", name, " and stamp: ", stamp);
    a += 1;	// keep track of number of versions total parsed
    w += 1;
    if (a % hundredth == 0) {
        console.log("incrementing the progress bar");
	move(); // I have a move function that increments a progress bar
    }
    versions.push([Object.freeze(name.toString()), Object.freeze(new Date(stamp.toString()))]);
});
// do we have a legit node to add now?
if (w > 0) {
    marker.weight = w; // number of items in the cluster
    marker.data.versions = versions; // hold all versions in data as array
    mks += 1; // keep track of total node ids parsed

    markers.push(marker);	// add to array used for filtering
    //console.log("adding marker to leaflet view");
    leafletView.RegisterMarker(marker); // add to map (not yet rendered)
}
````

###Want to parse JSON and CSV?

Check out [getdata.js](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/getdata.js) and use [Papa Parse](http://papaparse.com/).

###Papa Parse says it parses everything when streaming but it outputs blank lines.

try:
````Javascript
download: true,
````

###How can I show and hide the range selector on a Dygraph?

Let's first make it without the range selector.

````Javascript
dchart = new Dygraph(
        document.getElementById(div),
        file,
        {

            axisLineColor:'#09b0a5',
            colors:['#15A6B7','#FF7C33'],
            labelsDiv:"dy_legend",
            labelsSeparateLines: true,
            labelsKMG2: true,
			showRoller: false,
            customBars: false,
            legend: 'always',
            labelsDivStyles: { 'textAlign': 'right' },
            showRangeSelector: false,
            axisLabelFontSize: 11,
            callbacks ...
        }
);
````

Now, whenever you want, add or remove the range selector like so:

````Javascript
var addit = true; // or false if you want to remove it
// kill rangeselector object (this is not hcleared by dygraph)
delete dchart.rangeSelector_;
// update
dchart.updateOptions({ showRangeSelector: addit });
// resize so redraw is forced
var cur_width = $("#chart").width();
var cur_height = $("#chart").height();
dchart.resize(10, 10);
dchart.resize(cur_width, cur_height);
````

To see more, check out [mapcontrolchart.js](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/mapcontrolchart.js).

###How can I filter a Leaflet map?

Let me one up your question: let's filter it and calculate the leaderboards!

First of all, whenever you add a marker to the layer, add it to an array called markers as well.

````Javascript
var markers = [];
markers.push(some_marker);
````

Then we can iterate over that array.
````Javascript
// get current zoom bounds
var zoom = map.getBounds();
var hash = {};
var num = 0;
markers.forEach(function(m) {
    ++num;
    var wei = 0;
    var pos = m.position;
    var veruser = m.data.versions[0][0];
    var cver = 0;
    var isuser = (gUsername == "" || !gUsername) ? true : false;
    while (true) {
        try {
	    if (veruser == gUsername)
	        isuser = true;
	    verdate = m.data.versions[cver][1];
	    var inzoom = (zoom._southWest.lat <= m.position.lat && zoom._southWest.lng <= m.position.lng && zoom._northEast.lat >= m.position.lat && zoom._northEast.lng >= m.position.lng);
	    if (verdate.getDate() >= start.getDate() && verdate.getDate() <= end.getDate() && inzoom) {
	        ++wei;
		if (veruser in hash)
		    hash[veruser] += 1;
		else hash[veruser] = 1;
	    }
	    veruser = m.data.versions[++cver][0];
	} catch (err) { break; }
    }
    m.weight = wei;
    m.filtered = (m.weight == 0 || !isuser);
});
// process changes
leafletView.ProcessView();
// leaderboards calculation
var keys = [];
for (var key in hash)  {
    keys.push(key);
}
var r = keys.sort(function(a,b){ return hash[a] - hash[b]} );
var ret = new Array(5); // or instead of 5, however many you want to count in the leaderboards
for (var q = 0; q < 5 && q < r.length; q++) {
    ret[r[q]] = this.hash[r[q]];
}
var place = 0;
// then process your variables (ret, start, end) 
// where ret is the array of leaderboards, and start and end are the time range
// passed to the function to filter by
````

You can see more [here](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/js/updateui.js). 