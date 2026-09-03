Now that we have covered a broad range of configuration options, it is time to describe a realistic setting for running hroot in production. You probably have started a local server in development mode with the command `rails server`. When you did this, a small built in web server named webrick was started, this server is part of the rails distribution to enable developers to work, but this server is not a good choice to run a live site with many users.

In a production environment, you typically want to have a more powerful web server (apache, nginx), which runs your hroot installation. Unfortunately neither apache nor nginx in their base versions support Rails projects. A very good free option to run Rails projects using Apache is Phusion Passenger - we advise you to use this library for production mode. Installation and maintenance of a webserver is beyond the scope of this documentation, ask your local administrator or computer guy for help if you need assistance.

You can find the installation instructions and the software on this site:

https://www.phusionpassenger.com

There are several way of installing Phusion Passenger. On way is to follow the instructions in the manual of Phusion Passenger: 
https://www.phusionpassenger.com/docs/tutorials/deploy_to_production/

Both installation types will guide you through the setup, and setup typically involves the installation of several linux packages as a requirement. The documentation of Passenger is very good, so we would like to point you there for questions.

Once you have successfully installed Phusion Passenger, you can change the apache configuration to instruct Apache to serve your rails project. The location of the config files of Apache differs, you will typically have a virtual server for your domain you want to use for hroot. To configure a Rails project, you have to add the following code to your apache config file:


```apache
# HTTP: Redirect all traffic to HTTPS
<VirtualHost *:80>
  ServerName "www.your-server-name.org"
  ServerAdmin admin@your-server-name.org

  RewriteEngine On
  RewriteCond %{HTTPS} off
  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

# HTTPS: Production SSL Server
<VirtualHost *:443>
  ServerName "www.your-server-name.org"
  ServerAdmin admin@your-server-name.org

  DocumentRoot /path/to/your/installation/of/hroot/public

  <Directory /path/to/your/installation/of/hroot/public>
    RailsEnv production

    # This relaxes Apache security settings.
    AllowOverride all

    # MultiViews must be turned off.
    Options -MultiViews
    Require all granted
  </Directory>

  # SSL / TLS Configuration
  SSLEngine on
  SSLCertificateFile /etc/ssl/certs/hroot_fullchain.pem
  SSLCertificateKeyFile /etc/ssl/private/hroot_privkey.pem

  # Security Headers
  Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
  Header always set X-Content-Type-Options nosniff
  Header always set X-Frame-Options SAMEORIGIN
</VirtualHost>
```

### Automated Free SSL via Let's Encrypt (Certbot)
To obtain and automatically configure a free trusted SSL certificate for Apache:
```bash
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d www.your-server-name.org
```
Certbot will configure the SSL virtual host and automatically register a `systemd` renewal timer (`certbot.timer`). Test auto-renewal with:
```bash
sudo certbot renew --dry-run
```

> [!TIP]
> For advanced NGINX reverse-proxy setups, Puma systemd configurations, and institutional PKI certificates, see the dedicated **[[Webserver and SSL Setup]]** guide.


## Assets in the production environment

To speed up serving the static assets, these should get precompiled in a production environment. Missing this step is often also the reason for a broken layout once the server is put into production mode.

To generate the production ready CSS and JS files, run

    RAILS_ENV=production rails assets:precompile

This step must be repeated if you make changes to the javascript or CSS files of hroot.
