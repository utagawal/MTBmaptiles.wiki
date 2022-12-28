1. Clone https://github.com/IsraelHikingMap/graphhopper-docker-image-push
2. Run `bash build.sh`
3. Create the directory for data download and cache storage :
mkdir -p /var/data/gh/cache
3. Run the container with appropriate parameters.

It's important to give some memory to Java.

Example for maps.utagawavtt.com : 

```
docker run -p 8989:8989 -v /var/data/gh:/data -e JAVA_OPTS="-Xmx16g -Xms16g" israelhikingmap/graphhopper -i /data/france.osm.pbf -c /data/gh-config -o /data/cache -p vtt --host 0.0.0.0
```