`docker run --rm -v /var/data/sprites/utagawavtt/_svg:/app/icons -v /var/data/sprites/utagawavtt:/app/output ghcr.io/flother/spreet -r=1 icons output/utagawavtt`

This command:

Mounts your SVG directory /var/data/sprites/utagawavtt/_svg to /app/icons inside the container
Mounts your output directory /var/data/sprites/utagawavtt to /app/output inside the container
Uses icons as the input path (relative to the container's working directory)
Uses output/utagawavtt as the output path (relative to the container's working directory)

The sprite files (utagawavtt.json, utagawavtt.png) will be created in /var/data/sprites/utagawavtt/.

Change the option -r to -r=2 to create retina sprites (ratio =2) and to have also x3 and x4 generated to create utagawavtt@2x.json, utagawavtt@2x.png etc.