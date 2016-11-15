* GIT Submodules:
	* [Salsify's PHP JSON Streamer](https://github.com/salsify/jsonstreamingparser)
		* MAMP or XAMPP
		* php > 5.4
		* composer for php 
			* [instructions for Windows - php & Composer](http://i.justrealized.com/2013/install-composer-windows/)	
	* [PruneCluster](https://github.com/SINTEF-9012/PruneCluster)
	
Remember to [initialize and pull the submodules](http://stackoverflow.com/questions/1030169/easy-way-pull-latest-of-all-submodules), too.  Also, you need to initialize composer, and require the json streamer.

The following list of commands should (hopefully) work:

```bash
# go to the path in your MAMP/XAMPP/etc server where you plan to host the project
cd /path/to/your/server/htdoc
# clone the project
git clone https://github.com/maxvonhippel/NepalOSMHistory.git
cd NepalOSMHistory
# clone the submodules
git submodule update --init --recursive
# set up composer
cd server
# install composer - this part is a bit more tricky - see:
# https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx
php composer-setup.php --install-dir=bin --filename=composer
mv composer.phar /usr/local/bin/composer
composer
# ok, composer is installed, let's set up composer for our project
composer init
# just press return until it finishes, but say no to the bit about requiring stuff
composer require salsify/json-streaming-parser:dev-master
composer update
cd plugins/phpjson
composer update
```