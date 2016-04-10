Below is an example virtual host configuration for an Apache 2.4 reverse proxy for droppy. Make sure that the following modules are loaded:

- `mod_ssl`
- `mod_rewrite`
- `mod_proxy`
- `mod_proxy_wstunnel`

Additional tuning like in the [nginx configuration](https://github.com/silverwind/droppy/wiki/Nginx-reverse-proxy) might be necessary to make long-running uploads work correctly.

```apache
NameVirtualHost *:80
<VirtualHost *:80>
    ServerName droppy.example.com
    Redirect permanent / https://droppy.example.com/
</VirtualHost>

NameVirtualHost *:443
<VirtualHost *:443>
    ServerName droppy.example.com
    ErrorLog /var/log/httpd/droppy-error.log

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/droppy.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/droppy.example.com/privkey.pem

    RewriteEngine On
    RewriteCond %{REQUEST_URI}  ^/                     [NC]
    RewriteCond %{QUERY_STRING} socket                 [NC]
    RewriteRule /(.*)           ws://127.0.0.1:8989/$1 [P,L]

    ProxyPass         / http://127.0.0.1:8989/
    ProxyPassReverse  / http://127.0.0.1:8989/
</VirtualHost>
```