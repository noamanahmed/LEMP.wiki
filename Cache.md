
## Cache

By default all sites which are using FastCGI or Proxy pass directives will have caching enabled.


```sh
clear-cache -u $username
```

You can detect the cache status using X-Cache header. If this header is not present, its safe to assume that caching has been turned of for that specific vhost.

The helper script automatically clears nginx cache if you change versions, restore-backups etc

## Work In Progess
- Working on enable-cache and disable-cache utility scripts
- Use RamDisk to store nginx cache in memory
- Use Redis instead of Ram Disk (In future probably) 
