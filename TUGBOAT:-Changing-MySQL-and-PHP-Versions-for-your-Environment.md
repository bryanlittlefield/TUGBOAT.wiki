Within the `.env` file you can specify which version of php/mysql you would like to use by editing the `PHP_VERSION||MYSQL_VERSION` environment variable. You also can edit the `docker-compose.yml` file directly (not recommended) to declare an older image you would like to pull  (see below)

```
web:
    image: bryanjlittlefield/tugboat-php:7.2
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

- - - -

##  Supported Versions:

- **PHP**:
  - 8.1
  - 8.0 (`stable`)
  - 7.4
- **MySQL**:
  - 8.1
  - 8.0 (`stable`)
  - 5.7

###  No Longer Maintained:

- **PHP**:
  - 7.3
  - 7.2
  - 7.1
  - 7.0
  - 5.6
- **MySQL**:
  - 5.6
  - 5.5
- - - -
