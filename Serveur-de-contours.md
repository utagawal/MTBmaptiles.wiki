`docker run -d   --name contour-mvt-server   --restart unless-stopped   -v /var/data/mvt-server/config.json:/data/config.json   -p 127.0.0.1:3000:3000   wifidb/contour-mvt-server:latest   /data/config.json`

Contenu de config.json :

`{`
  `"sources": {`
    `"planet-contours": {`
      `"tiles": "pmtiles://https://terrain.utagawavtt.com/terrain/Planet_Merged_Sparse_2024_z0-Z16_cubic_webp_v2.pmtiles",`
      `"encoding": "mapbox",`
      `"maxzoom": 16,`
      `"contours": {`
        `"multiplier": 1,`
        `"thresholds": {`
          `"1": [600, 3000],`
          `"4": [300, 1500],`
          `"8": [150, 750],`
          `"9": [80, 400],`
          `"10": [40, 200],`
          `"11": [20, 100],`
          `"12": [10, 50],`
          `"14": [5, 25],`
          `"16": [1, 5]`
        `},`
        `"contourLayer": "contours",`
        `"elevationKey": "ele",`
        `"levelKey": "level",`
        `"extent": 4096,`
        `"buffer": 1,`
		
		`"subsampleBelow": 200,`
        `"overzoom": 0,`
        `"smooth": "chaikin",`
        `"smoothIterations": 2`
      `},`
	`"blankTileNoDataValue": 0,`
    `"blankTileSize": 256,`
    `"blankTileFormat": "png",`
	`"endpoint": "/contours/planet-contours/{z}/{x}/{y}.pbf"`
    `}`
  `},`
  `"server": {`
    `"port": 3000`
  `}`
`}`