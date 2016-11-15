The information on this page presumes that you use the same server database structure as we do.  More information on that structure can be found in the Wiki.  **NOTE** - all code in this wiki page is currently untested.  Proceed with caution.  We're figuring it out.

#Really Good Resources

This is a short list of the very best resources I've found relating to querying a Django database.  A more complete list of sources can be found at the bottom of this Wiki page.

* [Using Django querysets effectively](http://blog.etianen.com/blog/2013/06/08/django-querysets/)
* [Aggregation Django docs](https://docs.djangoproject.com/en/1.10/topics/db/aggregation/)
* [Exploring the Hstorefield in Django 1.8](http://matthewdaly.co.uk/blog/2015/08/01/exploring-the-hstorefield-in-django-1-dot-8/)
* [PostgreSQL specific model fields](https://docs.djangoproject.com/en/1.10/ref/contrib/postgres/fields/#std:fieldlookup-hstorefield.contains)

#Script

The rest of this Wiki page contains instructions for coding server-client interaction with Django and JSON data.  This page is probably the least complete/tested/developed of anything in the repo or wiki, so unless you really want to dive into the deep end of things breaking instantly, I'd recommend checking back in a few weeks and seeing if anything has been improved or tested 🎱 .

###Imports

We will be defining some Django operations here.  For these to work, you'll need some imports.

````PYTHON
import sys
import json
from django.http import JsonResponse
from django_hstore import hstore
from django_hstore.hstore import DictionaryField
from django.contrib.gis.geos import Point
from osmhistorynepal.models import Member, Feature # your appname.models, and your model names, here
from django.db.models import Count
from django.contrib.gis.geos import Polygon
from datetime import datetime
from django.db import connection
````

The Cards auto-update based on two JSON objects.  The JSON objects look like this:

###First JSON Object - Initialized on Page Load - TESTED, appears to work

* Nepal Statistics
 * Mappers
 * Buildings
 * Roads
 * Schools
 * Hospitals

We need to generate this first JSON object once a day on the server side, and provide it to the client.  We can create this with Django:

````PYTHON
# define the response obj
def nepal_statistics_view(request):
	# get all the objects
	ob = Feature.geoobjects
	# make our json obj
	nstat = {}
	# count the distinct mappers
	nstat['mappers'] = ob.all().values('uid').distinct().count()
	# count the distinct buildings
	nstat['buildings'] = ob.filter( \
		tags__values__contains=['building'] \
		).values( \
		"feature_type","feature_id" \
		).distinct().count()
	# count the distinct roads
	nstat['roads'] = ob.filter( \
		Q(tags__contains={'bridge':'yes'}) | \
		Q(tags__contains={'tunnel':'yes'}) | \
		Q(tags__values__contains=['highway']) | \
		Q(tags__values__contains=['tracktype']) \
		).values("feature_type","feature_id").distinct().count()
	# count the distinct schools
	nstat['schools'] = ob.filter( \
		Q(tags__values__contains=['school']) | \
		Q(tags__values__contains=['college']) | \
		Q(tags__values__contains=['university']) | \
		Q(tags__values__contains=['kindergarten']) | \
		Q(tags__values__contains=['music_school']) \
		).values("feature_type","feature_id").distinct().count()
	# count the distinct hospitals
	nstat['hospitals'] = ob.filter( \
		Q(tags__values__contains=['hospital']) \
		).values("feature_type","feature_id").distinct().count()
	# wrap it up in a json format and return it
	return JsonResponse(nstat)
````
To print this data (for debugging, or just when you receive it on the client end):
````PYTHON
# assuming blarg = JsonResponse(nstat)
print(blarg.content)
````
````BASH
> b'{"hospitals": 981, "mappers": 2405, "buildings": 142, "roads": 3420, "schools": 4181}`
````
(example data generated using [@MaZderMind](https://github.com/MaZderMind)'s up-to-early-2015 Nepal history extract)

###Second JSON Object - Initialized on Selection Change


| Selection Statistics | Nodes (first, second, third, search) |  Ways (first, second, third, search) |
|----------------------|--------------------------------------|--------------------------------------|
| Buildings_start      | Rank                                 | Rank                                 |
| Roads_start          | OSM Username                         | OSM Username                         |
| Schools_start        | Nodes                                | Ways                                 |
| Hospitals_start      | Most Frequently edited POI           | Most Frequently edited POI           |
| Buildings_end        | highlight                            | highlight                            |
| Roads_end            |                                      |                                      |
| Schools_end          |                                      |                                      |
| Hospitals_end        |                                      |                                      |

We need to generate this second JSON object given an arbitrary time range (`YYYY-MM-DDTHH:MM:SS+%ZZ`), bounding box (`min_lon, min_lat, max_lon, max_lat`), and (optionally) search query (`search=user:username`).  We can create this with Django:

````PYTHON
# define the response obj
def selection_statistics_view(request, start, end, \
    mn_x, mn_y, mx_x, mx_y, \
    user):
	# we assume that the start and end datetimes are localized
    # define our bounding box
    box = Polygon.from_bbox((mn_x, mn_y, mx_x, mx_y))
    # get all the objects
    ndtmp = Feature.geoobjects.filter(Q(point__contained=box) & Q(feature_type='node'))
    # get the unique ids from ndtmp as strings
strids = ndtmp.extra({'feature_id_str':"CAST( \
    feature_id AS VARCHAR)"}).order_by( \
    '-feature_id_str').values_list('feature_id_str',flat=True).distinct()
    # find all members whose ref values can be found in stride
    okmems = Member.objects.filter(ref__in=strids)
    # find all features containing one or more members in the accepted members list
    relsways = Feature.geoobjects.filter(members__in=okmems)
    # combine that with my existing list of allowed member-less features
    ob = relsways | ndtmp
    # for more, see: http://stackoverflow.com/questions/40585055/querying-objects-using-attribute-of-member-of-many-to-many/40602515#40602515
    # make our json obj
    stat = {}
    # selection statistics card
    sstat = {}
    # count the distinct buildings as of the start time
    bl = ob.filter(tags__values__contains=['building'])
    sstat['Buildings_start'] = bl.filter(timestamp__lte=start \
        ).values("feature_type","feature_id" \
        ).distinct().count()
    # count the distinct buildings as of the end time
    sstat['Buildings_end'] = bl.filter(timestamp__lte=end \
        ).values("feature_type","feature_id" \
        ).distinct().count()
    # count the distinct roads as of the start time
    rd = ob.filter( \
        Q(tags__contains={'bridge':'yes'}) | \
        Q(tags__contains={'tunnel':'yes'}) | \
        Q(tags__values__contains=['highway']) | \
        Q(tags__keys__contains=['tracktype']) )
    sstat['Roads_start'] = rd.filter(timestamp__lte=start).values( \
        "feature_type","feature_id").distinct().count()
    # count the distinct roads as of the end time
    sstat['Roads_end'] = rd.filter(timestamp__lte=end).values( \
        "feature_type","feature_id").distinct().count()
    # count the distinct schools as of the start time
    sc = ob.filter( \
        Q(tags__values__contains=['school']) | \
        Q(tags__values__contains=['college']) | \
        Q(tags__values__contains=['university']) | \
        Q(tags__values__contains=['kindergarten']) | \
        Q(tags__values__contains=['music_school']) )
    # count the distinct schools as of the end time
    sstat['Schools_end'] = sc.filter(timestamp__lte=end).values( \
        "feature_type","feature_id").distinct().count()
    sstat['Schools_end'] = sc.filter(timestamp__lte=end).values( \
        "feature_type","feature_id").distinct().count()
    # count the distinct hospitals as of the start time
    hs = ob.filter(tags__values__contains=['hospital'])
    sstat['Hospitals_start'] = hs.filter(timestamp__lte=start).values( \
        "feature_type","feature_id").distinct().count()
    sstat['Hospitals_end'] = hs.filter(timestamp__lte=end).values( \
        "feature_type","feature_id").distinct().count() 
    # wrap it into the greater structure
    stat['Selection Statistics'] = sstat
    # leaderboards
    # ways
    ws = ob.filter(Q(timestamp__range=[start,end]) & \
    	Q(feature_type='way')).values_list('user').annotate( \
    	num=Count('user')).order_by('-num')[:3]
    war = [ [ ("OSM Username",ws[0][0]), ("Ways",ws[0][1]), ("Rank","first") ] \
    	[ ("OSM Username",ws[1][0]), ("Ways", ws[1][1]), ("Rank","second") ] \
    	[ ("OSM Username", ws[2][0]), ("Ways", ws[1][1]), ("Rank","third")] ]
    # nodes
    ns = ob.filter(Q(timestamp__range=[start,end]) & \
    	Q(feature_type='node')).values_list('user').annotate( \
    	num=Count('user')).order_by('-num')[:3]
    nar = [ [ ("OSM Username", ns[0][0]), ("Nodes", ns[0][1]), ("Rank", "first") ] \
    	[ ("OSM Username", ns[1][0]), ("Nodes", ns[1][1]), ("Rank", "second") ] \
    	[ ("OSM Username", ns[2][0]), ("Noses", ns[1][1]), ("Rank", "third")] ]
    # put them in our stat object and find most freq. edited POI
    foundnodes = False
    foundways = False
    pres = [ "first", "second", "third" ]
    for index in range(len(pres)):
        # Nodes
        stat['Nodes'][pres[index]] = nar[index]
        stat['Nodes'][pres[index]]['Most Frequently Edited POI'] = \
        	ob.filter(Q(user=nar[index][0][1]) & \
            Q(timestamp__range=[start,end]) & \
            Q(feature_type='node')).raw('''SELECT k, v, count(*) \
            	as count FROM ( SELECT skeys(tags) AS k, svals(tags) \
            	as v, user, timestamp FROM populate_feature) AS t \
            	WHERE k='amenity' GROUP BY k, v ORDER BY count DESC LIMIT 1''')
        # http://stackoverflow.com/questions/12522966/django-orm-hstore-counting-unique-values-of-a-key
       	if user == stat['Nodes'][pres[index]]['OSM Username']:
            stat['Nodes'][pres[index]]['highlighted'] = True
            foundnodes = True
        # Ways
        stat['Ways'][pres[index]] = war[index]
        stat['Ways'][pres[index]]['Most Frequently Edited POI'] = \
        	ob.filter(Q(user=nar[index][0][1]) & \
            Q(timestamp__range=[start,end]) & \
            Q(feature_type='way')).raw('''SELECT k, v, count(*) \
            	as count FROM ( SELECT skeys(tags) AS k, svals(tags) \
            	as v, user, timestamp FROM populate_feature) AS t \
            	WHERE k='amenity' GROUP BY k, v ORDER BY count DESC LIMIT 1''')
        if user == stat['Ways'][pres[index]]['OSM Username']:
            stat['Ways'][pres[index]]['highlighted'] = True
            foundways = True
    # user search nodes
    if user != None and not foundnodes:
        stat['Nodes']['user']['OSM Username'] = user
        stat['Nodes']['user']['rank'] = ob.values('user').filter( \
            Q(timestamp__range=[start,end]) & Q(feature_type='node') \
            ).annotate('Nodes'=Count('user')).order_by('Nodes')[user]
        stat['Nodes']['user']['highlighted'] = True
        stat['Nodes']['user']['Most Frequently edited POI'] = \
        	ob.filter(Q(user=user) & \
            Q(timestamp__range=[start,end]) & \
            Q(feature_type='node')).raw('''SELECT k, v, count(*) \
            	as count FROM ( SELECT skeys(tags) AS k, svals(tags) \
            	as v, user, timestamp FROM populate_feature) AS t \
            	WHERE k='amenity' GROUP BY k, v ORDER BY count DESC LIMIT 1''')
    # user search ways
    if user != None and not foundways:
        stat['Ways']['user']['OSM Username'] = user
        stat['Ways']['user']['rank'] = ob.values('user').filter( \
            Q(timestamp__range=[start,end]) & Q(feature_type='way') \
            ).annotate('Ways'=Count('user')).order_by('Ways')[user]
        stat['Ways']['user']['highlighted'] = True
        stat['Ways']['user']['Most Frequently edited POI'] = \
            ob.filter(Q(user=user) & \
            Q(timestamp__range=[start,end]) & \
            Q(feature_type='way')).raw('''SELECT k, v, count(*) \
            	as count FROM ( SELECT skeys(tags) AS k, svals(tags) \
            	as v, user, timestamp FROM populate_feature) AS t \
            	WHERE k='amenity' GROUP BY k, v ORDER BY count DESC LIMIT 1''')
    # wrap it up in a json format
    return JsonResponse(stat)
````

###TODO / Major Limitations

Currently this does not actually work with ways or relations since it is selecting stuff based off of whether or not the point value falls within the bounding box but ways and relations are not single points.  Also, I haven't tested this at all, so it probably fails in any number of terrific ways.  So basically right now this is a rough draft / dumpster fire of garbage, but with some more work and some testing, it might evolve into a Mega Charizard X.

###Citations

In the interest of academic integrity, here are the sources that helped me write the above code: 

[one](http://opensurfaces.cs.cornell.edu/docs/querying.html), [two](https://docs.djangoproject.com/en/1.10/topics/db/queries/), [three](https://djangonauts.github.io/django-hstore/), [four](https://www.quora.com/How-do-I-use-Django-filter-with-multiple-values-on-the-same-query-field), [five](http://stackoverflow.com/questions/3483307/django-query-select-distinct-by-field-pairs), [six](https://realpython.com/blog/python/fun-with-djangos-new-postgres-features/), [seven](http://stackoverflow.com/questions/2428092/creating-a-json-response-using-django-and-python), [eight](http://stackoverflow.com/questions/32971397/how-to-do-spatial-lookup-contained-on-multipolygon-or-several-polygons), [nine](http://stackoverflow.com/questions/4668619/django-database-query-how-to-filter-objects-by-date-range), [ten](http://django.cowhite.com/blog/working-with-url-get-post-parameters-in-django/), [eleven](http://stackoverflow.com/questions/10040143/how-to-do-a-less-than-or-equal-to-filter-in-django-queryset), [twelve](http://stackoverflow.com/questions/27849794/check-if-multipolygon-contains-point-in-geodjango), [twelve](http://django.cowhite.com/blog/working-with-url-get-post-parameters-in-django/), [thirteen](http://stackoverflow.com/questions/12522966/django-orm-hstore-counting-unique-values-of-a-key), [fourteen](http://stackoverflow.com/questions/9495950/how-to-implement-associative-array-not-dictionary-in-python), [fifteen](http://stackoverflow.com/questions/1042596/get-the-index-of-an-element-in-a-queryset), [sixteen](http://stackoverflow.com/questions/1042596/get-the-index-of-an-element-in-a-queryset), [seventeen](http://stackoverflow.com/questions/4830824/simple-ranking-of-queryset-in-django-template), [eighteen](https://djangonauts.github.io/django-hstore/)