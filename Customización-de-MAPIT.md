# Install MapIt on debian

Debian
Version: Wheezy 7.3
Original apt sources.list:
	deb http://ftp.us.debian.org/debian/ wheezy main contrib non-free
	deb-src http://ftp.us.debian.org/debian/ wheezy main contrib non-free

	deb http://security.debian.org/ wheezy/updates main contrib non-free
	deb-src http://security.debian.org/ wheezy/updates main contrib non-free

	# wheezy-updates, previously known as 'volatile'
	deb http://ftp.us.debian.org/debian/ wheezy-updates main contrib non-free
	deb http://ftp.us.debian.org/debian/ wheezy-proposed-updates contrib non-free main
	deb http://ftp.debian.org/debian/ wheezy-backports main
	deb-src http://ftp.us.debian.org/debian/ wheezy-updates main contrib non-free


# Install Postgresql + postgis
https://wiki.postgresql.org/wiki/Apt
http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS21UbuntuPGSQL93Apt

	First add the repository

		sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

		sudo apt-get install wget ca-certificates

		q (to quit the message)

		wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

		sudo apt-get update

	Install postgresql + postgis

		sudo apt-get install postgresql-9.4-postgis-2.1 pgadmin3 postgresql-contrib

	Get PgRouting
	
		sudo apt-add-repository -y ppa:georepublic/pgrouting
		sudo apt-get update
		sudo apt-get install postgresql-9.4-pgrouting

	Enable admin pack

		sudo -u postgres psql
		CREATE EXTENSION adminpack;
		\q

	Create pgd user

		sudo su - postgres
		createuser -d -E -i -l -P -r -s data_mapit

	Enable postgis extention on postgres

		CREATE EXTENSION postgis;
		CREATE EXTENSION postgis_topology;
		CREATE EXTENSION fuzzystrmatch;
		CREATE EXTENSION postgis_tiger_geocoder;

# Install python and django
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-install-django-cms-on-a-debian-7-or-ubuntu-13-vps

	apt-get install libpq-dev python-dev libjpeg-dev libpng-dev


Install GeoDjango
https://docs.djangoproject.com/en/dev/ref/contrib/gis/install/#ubuntudebian

	sudo apt-get install binutils libproj-dev gdal-bin
	

2) Install mapIt from git

	sudo apt-get install memcached python-memcache
	git clone git://github.com/mysociety/mapit.git
	cd mapit
	cp conf/general.yml-example conf/general.yml
	vi conf/general.yml
		(edit db host, user and password)
	python setup.py install
	pip install virtualenv
	virtualenv .venv
	source .venv/bin/activate
	pip install -e .
	apt-get install python-lxml
	apt-get install python-dev libxml2 libxml2-dev libxslt-dev
	pip install --upgrade lxml
	bin/mapit_make_css
	python manage.py collectstatic
	python manage.py migrate		###Create the database schema
	
-- JUST TO TRY -> python manage.py runserver


Import data per country
 (from http://mapit.poplus.org/docs/self-hosted/import/gadm/)
	Download kmz file
	
	python manage.py mapit_generation_create \
    --commit --desc "Uruguay Data"

	python manage.py mapit_import     \
    --country_code    UY     \
    --generation_id   1      \
    --area_type_code  CTR    \
    --name_type_code  gadm   \
    --commit                 \
   /home/lito/URY_adm0.kml

	python manage.py mapit_import     \
    --country_code    UY     \
    --generation_id   1      \
    --area_type_code  STE    \
    --name_type_code  gadm   \
    --commit                 \
   /home/lito/URY_adm1.kml

	python manage.py mapit_import     \
    --country_code    UY     \
    --generation_id   1      \
    --area_type_code  LGA    \
    --name_type_code  gadm   \
    --commit                 \
   /home/lito/URY_adm2.kml

	python manage.py mapit_generation_activate --commit

Run mapit on apache as a django app
(from https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-apache-and-mod_wsgi-on-ubuntu-14-04)

	sudo apt-get install python-pip apache2 libapache2-mod-wsgi
	
#Create the apache virtual host file as follow:
#change path to correct values if different

	<VirtualHost *:80>
		ServerAdmin webmaster@mydomain.com 
		ServerName mapit.pormibarrio.uy
		ServerAlias www.mapit.pormibarrio.uy
		Alias /static /home/datauy/mapit/mapit/static
	    <Directory /home/datauy/mapit/mapit/static>
		Order allow,deny 
		Allow from all
		Require all granted
		Satisfy Any
	    </Directory>
	    <Directory /home/datauy/mapit/project>
		Order allow,deny
		Allow from all
		Require all granted
		Satisfy Any
		<Files wsgi.py>
			Require all granted
		</Files>
	    </Directory>
	    WSGIDaemonProcess mapit python-path=/home/datauy/mapit/.venv/lib/python2.7/site-packages
	    WSGIProcessGroup mapit
	    WSGIScriptAlias / /home/datauy/mapit/project/wsgi.py
	    ErrorLog /var/log/apache2/mapit_error.log
	    LogLevel Debug
	</VirtualHost>

#add the site
	
	a2ensite
	service apache restart


Create mapit admin user:
	
	python manage.py createsuperuser

To use:

Admin Console
http://mapit.pormibarrio.uy/admin

Somewhere in Canelones
http://mapit.pormibarrio.uy/point/4326/-56.2778421,-34.521939

The Pentagon
http://mapit.pormibarrio.uy/point/4326/-77.056267,17,38.871857

_____________________________________________________________________________________________________

Errors:
- No export script (klm?)
- Country map not working good.
- Latitude and longitude are in opposite order.