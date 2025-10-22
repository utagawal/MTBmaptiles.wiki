When a new version is available, stop the current docker, pull the new image, and start the docker.

`sudo docker stop tileserver-gl`

`sudo docker pull maptiler/tileserver-gl:latest`

`sudo docker rm tileserver-gl`

`sudo docker run --name tileserver-gl -d  -m 16GB --restart unless-stopped -it -v /var/data:/data -p 8080:8080 maptiler/tileserver-gl`

OU

`sudo docker run --name tileserver-gl -d  --init -m 16GB --memory-reservation 10GB --cpus=6 --ulimit nofile=65536:65536 --pids-limit=200 --restart=always -e NODE_ENV=production  -e NODE_OPTIONS="--max-old-space-size=14336" -e LIBGL_ALWAYS_SOFTWARE=1 -e UV_THREADPOOL_SIZE=8 -it  -v /var/data:/data  -p 8080:8080  maptiler/tileserver-gl`

OU

docker run --name tileserver-gl -d -m 20GB --memory-reservation 14GB --cpus=8 --ulimit nofile=65536:65536 --restart=always -e NODE_ENV=production 
  -e NODE_OPTIONS="--max-old-space-size=14336" -e LIBGL_ALWAYS_SOFTWARE=1 -it -v /var/data:/data -p 8080:8080 fmaptiler/tileserver-gl

To remove the old image (optional)

`sudo docker image prune`