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
    PassengerRuby /usr/local/rvm/wrappers/ruby-2.4.2/ruby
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