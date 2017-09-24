**List Virtual Volumes**

```
docker volume ls
```

**Create a Virtual Volume**

```
docker volume create --name mysqldb
```

**Get Info on a Virtual Volumes**

```
docker volume inspect [volume-name]
```

**List Orphaned Volumes**
```
docker volume ls -qf dangling=true
```

**Remove Orphaned Volumes**

```
docker volume rm $(docker volume ls -qf dangling=true)
```