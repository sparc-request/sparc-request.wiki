```
sudo -s

# as root

## optional instructions for making swap, not necessary if enough ram ##

mkswap /dev/xvdb

swapon /dev/xvdb

cp -iv /etc/fstab{,-$(date '+%y%m%d%H%M%S').bak}

vi /etc/fstab (add /dev/xvdf none swap sw 0 0)

mkdir -p /var/www/rails/

chown ec2-user:ec2-user /var/www/rails

yum install httpd mariadb mariadb-server mariadb-devel curb-devel httpd-devel apr-devel apr-util-devel

gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB

\curl -sSL https://get.rvm.io | bash

vi /etc/group (add ec2-user to rvm group)

# as ec2-user user

cd /var/www/rails

git clone git@github.com:sparc-request/sparc-request.git (need to add deploy key)

cd sparc-request

cp .ruby-gemset.example .ruby-gemset

rvm install ruby-2.4.2

cd ./

gem install bundler rake

bundle install --without development test

gem install passenger

rvmsudo passenger-install-apache2-module
```

`sudo vi /etc/httpd/conf.modules.d/00-passenger.conf (example file below)`

```
LoadModule passenger_module /usr/local/rvm/gems/ruby-2.4.2@sparc-request/gems/passenger-5.3.5/buildout/apache2/mod_passenger.so
<IfModule mod_passenger.c>
  PassengerRoot /usr/local/rvm/gems/ruby-2.4.2@sparc-request/gems/passenger-5.3.5
  PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.4.2@sparc-request/wrappers/ruby
</IfModule>
```

`sudo vi /etc/httpd/conf.d/sparc.conf (example file below)`

```
# Force SSL - this is turned off for now, enable this once you have certificates installed
NameVirtualHost *:80
<VirtualHost *:80>
    #    RewriteEngine on
    #    ReWriteCond %{SERVER_PORT} !^443$
    #    RewriteRule ^/(.*) https://%{HTTP_HOST}/$1 [NC,R,L]

    # ------------------------------------------------------------------------------------ #
    # Rails/SPARC Configuration
    # ------------------------------------------------------------------------------------ #

    DocumentRoot /var/www/rails/sparc-request/public

    #PassengerLogLevel 3
    #PassengerRuby /usr/local/rvm/wrappers/ruby-2.4.2/ruby
    RackEnv production

    #<Location /Shibboleth.sso>
    #  PassengerEnabled off
    #</Location>

    <Directory /var/www/rails/sparc-request/public>
      Allow from all
      Options -MultiViews
    </Directory>

    #sparc-request auth, disabled for now, enable once shibboleth is installed
    #    <Location /identities/auth/shibboleth/callback>
    #      AuthType shibboleth
    #      ShibRequireSession On
    #      require valid-user
    #    </Location>
</VirtualHost>
```

`vi config/database.yml (example file below)`

```
production:
  username: username
  password: ******
  adapter: mysql2
  encoding: utf8
  database: sparc_request
  pool: 5
  timeout: 5000
```

```
RAILS_ENV=production rake db:create

RAILS_ENV=production rake db:migrate

RAILS_ENV=production rails r initial_cm_creation

RAILS_ENV=production rake import_permissible_values

cp .env.example .env (change values)

Lastly, connect to the DB and change any settings (settings table) to what you want.  Mainly IP address
```