**List all Networks**

```
docker network ls
```

**Display detailed information on one or more networks**

```
docker network inspect [OPTIONS] NETWORK [NETWORK...]
```


**Delete Single Network**

```
docker network rm [Network_Name_or_ID_Here]
```

**Remove all unused networks**

```
docker network prune [OPTIONS]
```

**Delete all Networks**

```
docker network rm $(docker network ls |  awk '/ / { print $1 }')
```