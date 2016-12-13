Building this project required answering a huge amount of questions.  Here is a list of questions, and instructions for where in the code to find the answers.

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

1. If your internet connection is slow, and if you have decent amounts of RAM to work with, it may work better to enable GZIP on your Apache server and then download the GZIP'd file to the client with AJAX JQUERY and parse it once it's downloaded.  If your connection is not terrible, I think streaming (which is supported by Papa Parse) is probably the best.

2. It's best to put all the markers onto the Leaflet layer *first*, and then *second* put the layer on the map.

````Javascript
// on complete
if (map.hasLayer(leafletView) == false)
    map.addLayer(leafletView);
leafletView.ProcessView();
````

3. If you have multiple points with the same lat and lon you can put them into one line with a custom JSON spec, like I do.

````JSON
# first item
26609018,85.35783733,27.69895344,"{[Gagravarr:2007-03-18],[Skywave:2008-01-26],[katpatuka:2008-08-19],[katpatuka:2008-09-13],""[Claudius Henrichs:2008-10-08]"",""[Claudius Henrichs:2008-10-08]"",[MichaelCollinson:2008-10-22],""[Sven L:2010-06-24]"",[PlaneMad:2010-06-29],[HolgerJeromin:2015-03-06]}"
# second item
29922899,83.982666182353,28.2130106294118,"{[Eratosthenes:2007-06-03],[MichaelCollinson:2008-11-05],[MichaelCollinson:2009-01-06],[MichaelCollinson:2009-01-06],""[Sven L:2009-10-27]"",[jot:2010-09-11],""[OSMF Redaction Account:2012-07-20]"",[CRCulver:2012-12-29],[prabhasp:2013-08-04],[Aleks-Berlin:2014-01-25],[三二一:2014-02-22],[Kanchanbdr:2014-09-10],[AndrewBuck:2015-04-26],[PlaneMad:2015-05-05],""[Navaladi Arichunan:2015-10-29]"",[etajin:2015-11-22],[Alisha12:2016-08-24]}"
# etc ...
`````