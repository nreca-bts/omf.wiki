Please note that these instructions in this document might refer to omf.coop-specific directories, hosts, etc.

### Dev Deployment 

See the [Developer Documentation](https://github.com/dpinney/omf/wiki/Developer-Installation-Instructions).

### Production Quick Update

1. `ssh watt` to get to the machine.
2. sudo su to become root.
3. cd /omf/
4. ./cloudDeploy.sh

### Production Deployment

Note: on Linux, we hard link our own binaries. If you want to build your own, note that make install doesn’t work so great for gridlabd and the prereqs are not documented as far as I can tell. They do offer a redhat package of 2.2 which can be converted to an apt package. Note that the library versions they want are old, so you need to get libicu38_3.8-6ubuntu0.2_amd64.deb and libxerces27_2.7.0-5_amd64.deb and libcppunit-1.12 first.

We'll also need apache set up with mod-wsgi for serving large loads. Requires two apt packages: apt-get install apache2 libapache2-mod-wsgi.

Then we need a new user: useradd omfwsgi. Give him a password.

Change the owners because we sure as hell aren't running apache as root. chown -R omfwsgi /omf; chgrp -R omfwsgi /omf; chmod -R g+w /omf.

Oh, and we need mod_rewrite. Enable it with a2enmod rewrite.

Production bare bones Apache+mod-swgi config:
```
<VirtualHost *:80>
    ServerName omfwsgi
    WSGIDaemonProcess omf user=omfwsgi group=omfwsgi threads=5
    WSGIScriptAlias / /omf/omf.wsgi
    <Directory /omf/>
        WSGIProcessGroup omf
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
    ModPagespeedEnableFilters trim_urls
    RewriteEngine On
    RewriteCond %{HTTP:X-Forwarded-Proto} !https
    RewriteCond %{HTTP_USER_AGENT} !^ELB-HealthChecker
    RewriteRule . https://%{SERVER_NAME}%{REQUEST_URI} [NE, =L,R]
</VirtualHost>
```

Create this with pico /etc/apache2/sites-available/omfwsgi.

Symbolic link to define the site: ln -s /etc/apache2/sites-available/omfwsgi /etc/apache2/sites-enabled/omfwsgi.

We also want to set up mod-pagespeed. Download the [relevant .deb](https://developers.google.com/speed/pagespeed/module/download) and follow the install instructions. Keep the default filters.

To setup cluster support, hit the /omf/cloudDeploy.sh and pass it the S3 key. Ask David for it.

Also, for cluster support, we need a recent version of the python-boto library. 2.9 or thereabout. This is available in Debian testing, not stable. Use dpkg to directly install it.

### SSL Certificate Regeneration

When a cert expires, it needs to be "regenerated" according to Gandi's terminology. This just means doing the certificate signing process again. To do this:

1. Create a key pair with `openssl genrsa -des3 -out sslCert_KEY.pem 4096`
2. CSR request creation with `openssl req -new -key .\sslCert_KEY.pem -out sslCert_CSR.pem`
3. Upload CSR text to gandi. Do their email verification. Download completed cert as sslCert_CERT.cert and chain of vertification as sslCert_CHAIN.pem.
4. Translate cert to pem format: `openssl x509 -in sslCert_CERT.crt -out sslCert_CERT.der -outform DER; openssl x509 -in sslCert_CERT.der -inform DER -out sslCert_CERT.pem -outform PEM`.
5. Put on AWS [via their web interface](http://docs.aws.amazon.com/ElasticLoadBalancing/latest/DeveloperGuide/elb-update-ssl-cert.html). By the way, you can also use their awscli tool to do CRUD tasks to the certs. There's no web interface for those.

Note that updates can now (as of June 2016) be done without regeneration. Just upload a new cert .pem (downloadable from GANDI) and include the private key .pem (David has it) to AWS EC2 Elastic Load Balancer and you're done.

### Portable Download Version

Manual build process for a version of the OMF that runs off a thumb drive:

1. Create a folder OMFport.
2. Pull the entire source tree (omf/.*) and put it inside OMFport.
3. Take runPortable.bat from OMF source and put it in OMFport.
4. Add GoogleChromePortable to OMFport.
5. Add ppython27 to OMFport.
6. Take flask, jinja2 and werkzeug folders from their places in a normal system python install and put them in OMFport/ppython27/App/Lib/site-packages/.
7. Zip up OMFport and you're done.