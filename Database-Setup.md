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
13. I recommend additionally installing [Django-Extensions](https://github.com/django-extensions/django-extensions).  It has some super useful tools in it - most importantly for me, `shell_plus`, a Python interpreter for Django projects that lets you use your models and experiment without having to go to the trouble of importing stuff.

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

##settings.py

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

##models.py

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
You'll need to `makemigrations` and `migrate` before proceeding.  Read more [here](https://docs.djangoproject.com/en/1.10/topics/migrations/).

##BaseCommand

The next step is to install a [BaseCommand](https://docs.djangoproject.com/en/1.10/howto/custom-management-commands/) to populate our database with data.  Our BaseCommand is going to need some dependencies.  Install the following:

1. [LibOsmium](https://github.com/osmcode/libosmium) - Fast and flexible C++ library for working with OpenStreetMap data.  This thing has a **huge** amount of dependencies/prerequisites, and they are listed and documented in the GitHub page (which I linked to a sentence and a half ago).  And those dependencies have dependencies.  Which have their own dependencies.  Good luck.  
3. [PyOsmium](https://github.com/osmcode/pyosmium) - Python bindings for libosmium.  This thing also has its own dependencies.  See the GitHub, linked to 1.73 sentences ago, for more information.

Next, we're going to need to make some folders with some empty files in them.  Navigate in your terminal to your Django project folder, then to your app in that folder.  My app is called "import", but you can name yours whatever you want.  Now do the following.
````BASH
mkdir management
cd management
touch __init__.py
mkdir commands
cd commands
touch __init__.py
touch import.py
````
Next, open import.py.  This is going to be our BaseCommand.

###import.py

We need some imports.
````PYTHON
import sys # makes everything work
import copy # lets us copy, clone, save, access, etc. models
import pytz # we use this to wrangle with timestamps
import osmium # we use this to wrangle with OSM files

from datetime import datetime # we use this to make date objects for timestamp comparison
from django.core.management.base import BaseCommand # we use this to enable the BaseCommand for command-line use
from django_hstore import hstore # we use this to store and access key-value pairs
from django.contrib.postgres.operations import HStoreExtension # we need to enable the extension if it's not there
from django_hstore.hstore import DictionaryField # this helps with associative array stuff
from django.contrib.gis.geos import Point # we use this for longitude ,latitude pairs
from django.db import migrations # we use this to modify our database
from osmhistorynepal.models import Member, Feature # these are our models
````
We need a function that can tell if a point is inside a poly, so that we can decide if the point we are parsing is inside the country we are interested in mapping (in my case Nepal).
````PYTHON
poly = []
plyln = 0
# we begin by making out poly
def init_poly(polypath):
	global plyln
	lns = open(polypath, "r")
	for line in lns:
		try:
			vals = list(map(float, line.split()))
			if len(vals) == 2:
				poly.append((copy.deepcopy(vals[0]), copy.deepcopy(vals[1])))
				plyln += 1
		except ValueError:
			continue
	print("plyln:", plyln)

# we need to check if a place is in a poly
def point_inside_poly(x, y):
	inside = False
	p1x, p1y = poly[0]
	for i in range(plyln + 1):
		p2x, p2y = poly[i % plyln]
		if y > min(p1y, p2y) and y <= max(p1y, p2y) and x <= max(p1x, p2x):
			if p1y != p2y:
				xinters = (y - p1y) * (p2x - p1x) / (p2y - p1y) + p1x
			if p1x == p2x or x < xinters:
				inside = not inside
		p1x, p1y = p2x, p2y
	return inside
````
We need a global date stamp variable so we can see if stuff is newer than whenever we last updated the database.
````PYTHON
startdate = None
````
We need a class that can use PyOsmium to parse OSM features into a database.
````PYTHON
# parse the nodes, relations, and ways
class CounterHandler(osmium.SimpleHandler):
	def __init__(self):
		osmium.SimpleHandler.__init__(self)
		self.num_n = 0
		self.num_r = 0
		self.num_w = 0
		self.num_nr = 0
		self.num_rr = 0
		self.num_wr = 0
	def node(self, n):
		self.num_n += 1
		if self.num_n % 1000000 == 0:
			print("nodes completed:", self.num_n)
		go = False
		try:
			go = point_inside_poly(n.location.lon, n.location.lat)
		except osmium.InvalidLocationError:
			pass
		ts = pytz.utc.localize(n.timestamp)
		if ts > startdate and go:
			self.num_nr += 1
			if self.num_nr % 1000 == 0:
				print("nodes added to database:", self.num_nr)
			t = ''
			if n.tags:
				t = {}
				for tag in n.tags:
					t[tag.k] = tag.v
			m = []
			nf, created = Feature.geoobjects.update_or_create(
				feature_id = n.id,
				version = n.version,
				changeset = n.changeset,
				uid = n.uid,
				user = n.user,
				timestamp = ts,
				feature_type = "node"
			)
			nf.tags = t
			try:
				nf.point = Point(n.location.lon, n.location.lat)
			except osmium.InvalidLocationError:
				nf.point = (0, 0)
			nf.save()
			nf.members = m
			nf.save()
	def relation(self, r):
		self.num_r += 1
		if self.num_r % 1000000 == 0:
			print("relations completed:", self.num_r)
		go = False
		try:
			for member in r.members:
				if member.type == "node":
					if point_inside_poly(member.location.lon, member.location.lat):
						go = True
						break
		except osmium.InvalidLocationError:
			pass
		ts = pytz.utc.localize(r.timestamp)
		if ts > startdate and go:
			self.num_rr += 1
			if self.num_rr % 1000 == 0:
				print("relations added to database:", self.num_rr)
			t = ''
			if r.tags:
				t = {}
				for tag in r.tags:
					t[tag.k] = tag.v
			m = []
			rf, created = Feature.geoobjects.update_or_create(
				feature_id = r.id,
				version = r.version,
				changeset = r.changeset,
				uid = r.uid,
				user = r.user,
				timestamp = ts,
				feature_type = "relation"
			)
			rf.tags = t
			if r.members:
				for member in r.members:
					g = Member(ref = member.ref, reftyle = member.type, refrole = member.role)
					g.save()
					rf.save()
					rf.members.add(g)
			rf.save()
	def way(self, w):
		self.num_w += 1
		if self.num_w % 1000000 == 0:
			print("ways completed:", self.num_w)
		go = False
		try:
			for node in w.nodes:
				if point_inside_poly(node.location.lon, node.location.lat):
					go = True
					break
		except osmium.InvalidLocationError:
			pass
		ts = pytz.utc.localize(w.timestamp)
		if ts > startdate and go:
			self.num_wr += 1
			if self.num_wr % 1000 == 0:
				print("ways added to database:", self.num_wr)
			t = ''
			if w.tags:
				t = {}
				for tag in w.tags:
					t[tag.k] = tag.v
			wf, created = Feature.geoobjects.update_or_create(
				feature_id = w.id,
				version = w.version,
				changeset = w.changeset,
				uid = w.uid,
				user = w.user,
				timestamp = ts,
				feature_type = "way"
			)
			wf.tags = t
			if w.nodes:
				for node in w.nodes:
					loc = ""
					try:
						loc = str(node.location.lon) + "," + str(node.location.lat)
					except osmium.InvalidLocationError:
						loc = "0,0"
					g = Member(ref = node.ref, \
						reftype = "node", \
						refrole = loc)
					g.save()
					wf.save()
					wf.members.add(g)
			wf.save()
````
And lastly, we need to enable and define the BaseCommand.
````PYTHON
class Command(BaseCommand):
	def add_arguments(self, parser):
		parser.add_argument('filepath')
		parser.add_argument('startdate')
		parser.add_argument('polyfile')
	def handle(self, *arge, **options):
		global startdate
		filename = options['filepath']
		polypath = options['polyfile']
		startdateunaware = datetime.strptime(options['startdate'], '%Y-%m-%d-%H:%M:%S')
		startdate = startdateunaware.replace(tzinfo=pytz.UTC)
		init_poly(polypath)
		n = CounterHandler()
		n.apply_file(filename)
		print("Done!")
````
Now go back into **settings.py** and add your base command name to the INSTALLED_APPS list.  From now on, you should be able to parse any `osh.pbf` or `osm.pbf` file to your database by executing the following:
````BASH
python manage.py command-name path-to-osh/osh-file start-date path-to-poly-file
````
For example, in my case, I could import all of the data from the planet history dump which falls within the border of Nepal like this:
````BASH
python manage.py populate nepal.osh.pbf 2014-12-22-03:48:01 /media/sf_SharedFolderVM/nepal.poly.txt
````
You can find poly files on GeoFabrik.  For example, the Nepal .poly is [here](http://download.geofabrik.de/asia/nepal.html).