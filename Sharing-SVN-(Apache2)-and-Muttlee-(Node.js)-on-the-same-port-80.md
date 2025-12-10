This is how I run Apache2 and Node on the same network. For convenience I am running SVN and Muttlee on different servers on the same network. SVN uses http port 80 and so does Muttlee. To do this I installed mod_proxy into Apache and set up a Proxy redirect based on the domain name.

What it does is that any request from www.xenoxxx.com gets forwarded to Muttlee which is a different server. teastop.plus.com requests are served by the Apache2 server.

First install some stuff

```sudo apt-get install libxml2-dev -y
sudo apt-get install -y build-essential
```
Now enable the modules
```bash
sudo a2enmod
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_ajp
sudo a2enmod rewrite
sudo a2enmod deflate
sudo a2enmod headers
sudo a2enmod proxy_balancer
sudo a2enmod proxy_connect
sudo a2enmod proxy_html
```
Then sudo /etc/apache2/sites-enabled/ and add this code

```# Forward to the node server (Muttlee) if it comes from www.xenoxxx.com
<VirtualHost *:80>
  ServerName www.xenoxxx.com
  ErrorLog   "/var/log/httpd/com.xenoxxx.local-error_log"
  CustomLog  "/var/log/httpd/com.xenoxxx.local-access_log" common
  ## Here's our magic
  ProxyRequests off

  <Proxy *>
    Order deny,allow
    Allow from all
  </Proxy>

  <Location /> # no, this closing tag is not a typo
    ProxyPass http://192.168.1.22:8080/
    ProxyPassReverse http://192.168.1.22:8080/
  </Location>
</VirtualHost>

# Teefax repo teastop.plus.com uses Apache to serve from /var/www/html
<VirtualHost *:80>


  ServerName teastop.plus.com
  ErrorLog   "/var/log/httpd/com.plus.teastop.local-error_log"
  CustomLog  "/var/log/httpd/com.plus.teastop.local-access_log" common

        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

#       ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

#       ErrorLog ${APACHE_LOG_DIR}/error.log
#       CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```
To merge servers you can add multiple proxies like this:
```
    ProxyPass /main http://192.168.1.22:3000/
    ProxyPassReverse /main http://192.168.1.22:3000/
    ProxyPass / http://192.168.1.22:8080/
    ProxyPassReverse / http://192.168.1.22:8080/
```
Finally restart apache2
`sudo systemctl restart apache2`