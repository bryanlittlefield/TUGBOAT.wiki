Within the `docker-compose.yml` file you can update which version of the image to pull by specifying version in replace of latest (see below)

```
web:
    image: bryanjlittlefield/tugboat-php:5.6
    volumes:
        - ./var/log/apache2:/var/log/apache2
        # Example of a Host Mounted Volume
        - ./var/www/html:/var/www/html
```        

```
db:
    image: bryanjlittlefield/tugboat-mysql:5.6
    volumes:
        - ./var/lib/mysql:/var/lib/mysql
```

> Currently TUGBOAT supports MySQL 5.5, 5.6, 5.7 and PHP Versions 5.6, 7.0, 7.1
