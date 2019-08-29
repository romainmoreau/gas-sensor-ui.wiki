# Initial server configuration and deployment
* `npm run build --prod`
* `apt install nginx`
* Copy `dist/gas-sensor-ui` files to `/var/www/html/`
* Add in `/etc/nginx/sites-enabled/default`:
```
        location /api {
                proxy_pass http://localhost:9090/;
        }
```
* `service nginx restart`