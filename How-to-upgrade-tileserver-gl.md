When a new version is available, stop the current docker, pull the new image, and start the docker.

`sudo docker stop tileserver-gl`

`sudo docker pull maptiler/tileserver-gl:latest`

`sudo docker rm tileserver-gl`

`sudo docker run --name tileserver-gl -d  -m 16GB --restart unless-stopped -it -v /var/data:/data -p 8080:8080 maptiler/tileserver-gl`

OU

`sudo docker run --name tileserver-gl -d  -m 16GB --memory-reservation 10GB --cpus=7 --ulimit nofile=65536:65536  --restart=always -e NODE_ENV=production  -e NODE_OPTIONS="--max-old-space-size=16384" -it  -v /var/data:/data  -p 8080:8080  maptiler/tileserver-gl`

To remove the old image (optional)

`sudo docker image prune`