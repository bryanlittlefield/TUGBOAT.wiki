**Run docker-compose.yml files**

```
docker compose up -d
```

**Shut down Environment**

```
docker compose down
```

**Rebuild images before starting containers**

```
docker compose up --build
```

**Example Compose File (docker-compose.yml)**
```
wordpress:
	# build: .
	image: wordpress
	links:
		- db:mysql
	ports:
		- 80:80
	volumes:
		- ~/Sites/docker/public:/var/www/html
db:
	image: mysql
	ports:
		- 3306:3306
	environment:
		MYSQL_ROOT_PASSWORD: password
		MYSQL_DATABASE: wordpress
	volumes:
		- mysqldb:/var/lib/mysql
```