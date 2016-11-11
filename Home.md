Welcome to the NepalOSMHistory wiki!

**NepalOSMHistory** is a project by Max von Hippel, on a Dartmouth Dickey Center International Internship, and Sazal Sthapit and Paras Shrestha, of [Kathmandu Living Labs](http://kathmandulivinglabs.org/).  It is an effort to create user engagement visualization tools with full history data for [OpenStreetMap](http://openstreetmap.org/).  

###Data

You can use this project to visualize data from anywhere in the world, but ours comes from the [OSM Full History Planet Dump](http://planet.openstreetmap.org/planet/full-history/), which we parse to a GeoDjango/PostGIS database using [PyOsmium bindings](https://github.com/osmcode/pyosmium) on our Django Base Command.  

As of 5 November 2016, if you count each version of each feature as unique, the full history dump for the world contained:
 * 5,486,859,684 nodes
 * 18,423,892 relations
 * 713,390,264 ways

Running my import Django Base Command in a VirtualBox Ubuntu 16.0.4 virtual machine on a Windows 10 host box, I was able to parse all of Nepal to PostGIS in about 1 week.  I am sure there must be more efficient ways to do this than the way I did it, so if you have a better solution, please let me know!