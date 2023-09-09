# Data

## Planet ready OSM tiles in MBtile format

[https://osm.dbtc.link/mbtiles/](https://osm.dbtc.link/mbtiles/)

Update schedule:

* Planet: weekly (As you can see the planet file has the [LZ4](https://lz4.github.io/lz4/) extension, this is a compression-algorithm which a very good speed/size ratio and reduces the size with about 20-25 GB.)

This can also be self-generated using this projects :
* Powerfull Hardware (32GB RAM min) : [Planetiler](https://github.com/onthegomap/planetiler)
* Less powerfull HW (4GB RAM min) : [lambdajack/sequentially-generate-planet-mbtiles](https://github.com/lambdajack/sequentially-generate-planet-mbtiles)

## Elevation data

Planet altitudes in GeoTiff format (30 m resolution)
server : ftp.eorc.jaxa.jp
folder : /pub/ALOS/ext1/AW3D30/release_v2012_single_format

To get specific areas :
[https://www.eorc.jaxa.jp/ALOS/en/aw3d30/data/index.htm](https://www.eorc.jaxa.jp/ALOS/en/aw3d30/data/index.htm)

Alternative data from Mapzen can be downloaded from Amazon : https://www.mapzen.com/blog/terrain-tile-service/

Or https://github.com/tilezen/joerd

# Server configuration for map generation

## Serving maps

Serves map tiles on the web taken from MBTiles files and style.json file (can be edited with maputnik)

[Tileserver-GL](https://github.com/maptiler/tileserver-gl)

Web server NGinx is in front and configured in https with caching


## MTB map creation

### Tiles Generation and computation

#### OpenStreetMap tile generation compatible with Openmaptiles 

* PC with 32GB mini for the Planet : [Planetiler](https://github.com/onthegomap/planetiler)
* For low specs hardware : [sequentially-generate-planet-mbtiles](https://github.com/lambdajack/sequentially-generate-planet-mbtiles)


#### Terrain RGB, Contours and Hillshading generation

* https://github.com/nst-guide/terrain/blob/master/README.md
* https://makina-corpus.com/sig-webmapping/optimisation-tuiles-mnt-rgb-ombrage-dynamique-mapbox-gl-maplibre-gl

#### Map Style (Mapbox format)

#### WYSIWYG editor

https://maputnik.github.io/editor

#### Inspiration maps styles

* CyclOSM : https://github.com/cyclosm/cyclosm-basic-gl-style/blob/master/style.json
* Opentopomap : https://github.com/der-stefan/OpenTopoMap/blob/master/vector/opentopomap.json
* Isreali Bike Map : https://github.com/IsraelHikingMap/VectorMap/blob/master/Styles/ilMTB.json
* OSM Liberty : https://github.com/maputnik/osm-liberty
* Komoot : https://tiles-api.maps.komoot.net/v1/style.json

### Glyphs

* Mapbox Maki icons : https://labs.mapbox.com/maki-icons/
* OSM icons : https://github.com/gravitystorm/openstreetmap-carto/tree/master/symbols

Sprite generation for Glyphs uses : https://github.com/macteo/spritezero-docker

See [this page](https://github.com/utagawal/MTBmaptiles/wiki/How-to-generate-sprites-from-.svg-files).

## Alternative real time tile server with automatic updates

[Makina-maps](https://github.com/makina-maps/makina-maps)