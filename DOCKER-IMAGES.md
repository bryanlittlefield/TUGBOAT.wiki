**List Images**
```
docker images
```

**Remove Image**
```
docker rmi [image_name]
```

**Remove ALL Images**

```
docker rmi $(docker images -q)
```

**View Orphaned Images (un-tagged)**

```
docker images --filter dangling=true
```

**Remove Orphaned Images (un-tagged)**

```
docker rmi -f $(docker images --filter dangling=true -q)
```
