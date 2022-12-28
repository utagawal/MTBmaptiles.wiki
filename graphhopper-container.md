## Build the doker image
1. Clone https://github.com/IsraelHikingMap/graphhopper-docker-image-push
2. Run `bash build.sh`
## Run the docker image
1. Create the directory for data download and cache storage : `mkdir -p /var/data/gh/cache`
2. Run the container with appropriate parameters (it's important to give some memory to Java).

Example for maps.utagawavtt.com : 

```
docker run --name graphhopper -d -p 8989:8989 -v /var/data/gh:/data -e JAVA_OPTS="-Xmx16g -Xms16g" israelhikingmap/graphhopper -i /data/france.osm.pbf -c /data/gh-config -o /data/cache -p vtt --host 0.0.0.0
```