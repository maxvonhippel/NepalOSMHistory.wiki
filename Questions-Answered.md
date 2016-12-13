Building this project required answering a huge amount of questions.  Here is a list of questions, and instructions for where in the code to find the answers.

###My libraries aren't working, or my data isn't loading into my chart/map/etc

More often than not these sorts of problems arose from an incorrect ordering of imports.  For example, you have to import jQuery before importing any scripts which use jQuery.  To see a well-ordered list of imports, check out [index.php](https://github.com/maxvonhippel/NepalOSMHistory/blob/master/index.php).

````HTML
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