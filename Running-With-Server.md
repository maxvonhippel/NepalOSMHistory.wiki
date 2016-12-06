Note: these instructions presume you have finished the server setup as explained [here](https://github.com/maxvonhippel/OSMHistoryServer/wiki/Basic-Setup-Tutorial).

##Install the Client

Navigate to the root directory of your droplet or whatever machine you set up the server on.

````BASH
sudo apt-get update
sudo cp -r /var/lib/mysql/ /usr/lib/mysql
rm -r /var/lib/mysql/
sudo ln -s /usr/lib/mysql /var/lib/mysql
sudo apt-get install apache2
# for the next step, replace server_domain_or_IP with your actual server name or global ip
sudo echo "ServerName server_domain_or_IP" >> /etc/apache2/apache2.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
sudo ufw allow in "Apache Full"
sudo apt-get install php libapache2-mod-php php-mcrypt
sudo nano /etc/apache2/mods-enabled/dir.conf
# move index.php to be right after DirectoryIndex, so it's
# DirectoryIndex index.php index.html .. etc
# Ctrl-X, Y, ENTER
sudo systemctl restart apache2
# make sure it's all cool
sudo systemctl status apache2
# just type q to exit the status message
# where should we put our project?
cat /etc/apache2/sites-enabled/000-default.conf
# look for the DocumentRoot /var/www/html type entry
cd /var/www/html/
# install our project
git clone https://github.com/maxvonhippel/NepalOSMHistory.git
git submodule update --init --recursive
sudo systemctl restart apache2
cd
cd OSMHistoryServer
source venv/bin/activate
./dailyfiles.sh
sudo -E gunicorn geodjango.wsgi:application --workers 3 --timeout 300 --log-level=debug -b 0.0.0.0:8080
````

You can find more in the DigitalOcean tutorial [here](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04).  Now let's make sure it works.  Navigate to:

> http://server_domain_or_IP/NepalOSMHistory/

And it should display the client.