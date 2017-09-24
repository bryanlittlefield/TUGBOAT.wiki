> *Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries TLDR; anything you can install on a server*

**Run Container(s)**

```
docker run [container]
-d = run in background
-v = set volume sync ~/your/drive/path:/var/www/html
-p 80:80 open ports
```

**Remove/Delete Local Containers**

```
docker rm [container_id]
```

**Remove/Delete ALL Containers**

```
docker rm $(docker ps -a -q)
```

**Delete all stopped containers**
```
docker rm $( docker ps -q -f status=exited)
```

**Stop Local Container**
```
docker stop [container_id]
```

**Stop ALL Local Containers**
```
docker stop $(docker ps -a -q)
```

**Create a Volume to Store your Data**

```
docker volume create --name mysqldb
```

**List Containers (Running or Stopped)**

```
docker ps -a
```

**SSH into Docker Container (Web Server)**

```
docker exec -i -t [container-name] bash
```