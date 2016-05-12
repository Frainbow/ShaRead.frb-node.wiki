# Modules
$ sudo a2enmod proxy

$ sudo a2enmod proxy_http

$ sudo a2enmod ssl

$ sudo service apache2 restart

# Sites
$ sudo a2ensite sharead

$ sudo a2ensite sharead-ssl

$ sudo service apache2 reload

## sharead.conf

```xml
<VirtualHost *:80>
    ServerAdmin tlkuo.frb@gmail.com
    ServerName sharead-api.frb.tw
    ProxyPass / http://localhost:3000/
</VirtualHost>
```