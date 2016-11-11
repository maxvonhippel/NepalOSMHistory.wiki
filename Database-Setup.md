If you want to generate your own data for the Server to stream to the Client, it may help to build a PostGIS GeoDjango database.  At the very least, that's what I did.  Here's how I did it.

#Dependencies

For this to work, you need to install a huge amount of stuff.  I'm fairly certain that the following list has everything in it, but if you try this and run into trouble let me know.

1. [GEOS](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/geos/) - Geometry Engine.
2. [PROJ.4](https://github.com/OSGeo/proj.4/wiki) - Cartography Projections Library.
3. [GDAL](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/gdal/) - Geospatial Data Abstraction Library.
4. [PostGreSQL](http://postgresql.org/) - The World's Most Advanced Open-Source Database.
5. [PostGIS](http://postgis.net) - Spatial and Geographic objects for PostgreSQL.
6. [Python](https://www.python.org) - A Really Easy Programming Language.
7. [Pip](https://pip.readthedocs.io/en/stable/#) - A Package Manager for Python.
8. [Apache](https://www.apache.org) - [a violent street ruffian, originally in Paris](https://en.oxforddictionaries.com/definition/apache).  Just kidding.  An HTTP Server.
9. [Mod_wsgi](http://modwsgi.readthedocs.io/en/develop/) - Apache stuff for Python.
10. [Virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/) - A sort of Python dependency quarantine tool, or something, I guess.
11. [bin-utils, KingChaos, psycopg2, etc](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/install/) - A bunch of stuff that's explained better in the official docs than I'd be likely to manage here.
12. Probably some other garbage I don't even remember, I guess it'll become evident when your terminal yells at you that you're missing something.  Good luck.

#Getting Started

I used a bunch of online tutorials to get started. Here are the ones I found most helpful.

1. [Official Model API](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/model-api/)
2. [Official GeoDjango Installation docs](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/install/)
3. [A Guide to Testing in Django](http://toastdriven.com/blog/2011/apr/10/guide-to-testing-in-django/)
4. [Introduction to PostGIS](http://www.bostongis.com/?content_name=postgis_tut01)
5. [Howto install Postgresql and PostGIS on Ubuntu Trusty 14.04 with secure tunnel for connections](http://www.saintsjd.com/2014/08/13/howto-install-postgis-on-ubuntu-trusty.html)

A few tips:

1. You need to enable all the extensions for the GIS stuff and the extension for `hstore` in PSQL.
2. Either put your `virtualenv` in the directory of your Django project, or put both in a folder which contains nothing else, so you don't accidentally delete your `virtualenv` later on as I may have done.

#Django Stuff

At this point I presume you've gotten the dependencies on your computer and figured out how to initialize a Django project with an app in it.  The next step is to modify your basic, empty Django project to look like my awesome, sort-of-developed one.  Here are the steps involved in accomplishing that.

##Settings.py

Modify your `settings.py` as follows:

1. You need to add GIS stuff and your app name to INSTALLED_APPS
````PYTHON
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.postgres',
    'django.contrib.gis',
    'django_hstore',
    'osmhistorynepal', # your app name
]
````
2. Set the `ENGINE` in `DATABASES` to 'django.contrib.gis.db.backends.postgis'

##Models.py

You need a spatially enabled model to hold stuff.  To start with, you need to import some stuff.
````PYTHON
from __future__ import unicode_literals
from django.contrib.gis.db import models
from django.db.models import fields
from django_hstore import hstore
````
I based my models more or less on the GEOJSON spec because I figured smart people likely spent a lot of time designing that thing so why not just copy that.  I have a Feature model which holds relations, ways, and nodes, and a Member model which can server as basically a pointer to another Feature.  In instances where a Feature has other Features inside it (for example a way, which is made up of nodes), I point to those internal Features by feature_id and feature_type with a Member.  I store all the Members of a Feature in a ManyToManyField, which is, grossly speaking, sort of like a list of objects.
````PYTHON
class Member(models.Model):
	ref = models.CharField(max_length=200)
	reftype = models.CharField(max_length=200)
	refrole = models.CharField(max_length=200)
	def __str__(self):
		return self.ref

class Feature(models.Model):
	feature_id = models.BigIntegerField(default=0) # the OSM id of the feature
	version = models.IntegerField(default=0) # how many times the feature has been edited before this
	changeset = models.BigIntegerField(default=0) # points to when/where it was modified in OSM
	uid = models.CharField(max_length=200) # id of the user who created or edited the feature
	user = models.CharField(max_length=200) # username of the user who created or edited the feature
	point = models.PointField(srid=4326, geography=True, blank=True, null=True) # lon, lat for node
	geoobjects = models.GeoManager() # manager to hold stuff so I can query through Django
	timestamp = models.DateTimeField() # when was this thing edited or created
	tags = hstore.DictionaryField() # a key value list of tags (e.g., building=hospital)
	tagmanager = hstore.HStoreGeoManager() # lets me iterate over tags
	members = models.ManyToManyField(Member) # list of members (for relations and ways)
	feature_type = models.CharField(max_length=18) # is this a node, a relation, or a way?
        # feature_id is only unique to a given feature_type and will likely have multiple versions
	class Meta:
		unique_together = (('feature_id', 'version', 'feature_type'),)
````