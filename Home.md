Welcome to the NepalOSMHistory wiki!

**NepalOSMHistory** is a project by Max von Hippel, on a Dartmouth Dickey Center International Internship, and Sazal Sthapit and Paras Shrestha, of [Kathmandu Living Labs](http://kathmandulivinglabs.org/).  It is an effort to create user engagement visualization tools with full history data for [OpenStreetMap](http://openstreetmap.org/).  

<div id="data">###Data</div>

You can use this project to visualize data from anywhere in the world, but ours comes from the [OSM Full History Planet Dump](http://planet.openstreetmap.org/planet/full-history/), which we parse to a GeoDjango/PostGIS database using [PyOsmium bindings](https://github.com/osmcode/pyosmium) on our Django Base Command.  

As of 5 November 2016, if you count each version of each feature as unique, the full history dump for the world contained:
 * 5,486,859,684 nodes