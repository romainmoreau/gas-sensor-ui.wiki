# Initial server configuration and deployment
* `npm run build --prod`
* `apt install nginx`
* Copy `dist/gas-sensor-ui` files to `/var/www/html/`
* Add in the `http` section of `/etc/nginx/nginx.conf`:
```
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }
```
* Add in the `server`section of `/etc/nginx/sites-enabled/default`:
```
        location /api/ {
                proxy_pass http://localhost:8080/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection $connection_upgrade;
                proxy_set_header Host $http_host;
        }
```
* `service nginx restart`