The information on this page presumes that you use the same server database structure as we do.  More information on that structure can be found in the Wiki.

The Cards auto-update based on two JSON objects.  The JSON objects look like this:

**First JSON Object - Initialized on Page Load**

* Nepal Statistics
 * Mappers
 * Buildings
 * Roads
 * Schools
 * Hospitals

We need to generate this first JSON object once a day on the server side, and provide it to the client.  We can create this with Django:

````Python


````

**Second JSON Object - Initialized on Selection Change**

* Selection Statistics
 * Buildings_start
 * Roads_start
 * Schools_start
 * Hospitals_start
 * Buildings_end
 * Roads_end
 * Schools_end
 * Hospitals_end

* Nodes
 * first
    * Rank
    * OSM Username
    * Nodes
    * Most Frequently edited POI
 * second
    * Rank
    * OSM Username
    * Nodes
    * Most Frequently edited POI
 * third
    * Rank
    * OSM Username
    * Nodes
    * Most Frequently edited POI

* Ways
 * first
    * Rank
    * OSM Username
    * Ways
    * Most Frequently edited POI
    * highlight
 * second
    * Rank
    * OSM Username
    * Ways
    * Most Frequently edited POI
 * third
    * Rank
    * OSM Username
    * Ways
    * Most Frequently edited POI

We need to generate this second JSON object given an arbitrary time range (`YYYY-MM-DDTHH:MM:SS+%ZZ`), bounding box (`min_lon, min_lat, max_lon, max_lat`), and (optionally) search query (`search=user:username`).  We can create this with Django:

````Python


````

	