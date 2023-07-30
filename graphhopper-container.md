## Build the docker image
1. Clone https://github.com/IsraelHikingMap/graphhopper-docker-image-push
2. Run `bash build.sh`
## Run the docker image
1. Create the directory for data download and cache storage : `mkdir -p /var/data/gh/cache`
2. Run the container with appropriate parameters (it's important to give some memory to Java).

Example for maps.utagawavtt.com : 

```
docker run --name graphhopper -d -m 16GB --restart unless-stopped -it -p 8989:8989 -v /var/data/gh:/data -e JAVA_OPTS="-Xmx16g -Xms16g" israelhikingmap/graphhopper -i /data/france.osm.pbf -c /data/gh-config.yml -o /data/cache -p vtt --host 0.0.0.0
```
## Generate data
In case of a new pbf file, we can generate the "cached" data in another container.

Example to generate datas of planet : 
```
docker run --name graphhopper-temp -d -v /var/data/gh:/data -e JAVA_OPTS="-Xmx16g -Xms16g" israelhikingmap/graphhopper -i /data/planet.osm.pbf -c /data/gh-config.yml -o /data/planet-cache -p vtt --host 0.0.0.0
```