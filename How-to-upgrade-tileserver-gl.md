When a new version is available, stop the current docker, pull the new image, and start the docker.

`sudo docker stop tileserver-gl`

`sudo docker pull maptiler/tileserver-gl:latest`

`sudo docker rm tileserver-gl`

`sudo docker run --name tileserver-gl -d  -m 16GB --restart unless-stopped -it -v /var/data:/data -p 8080:8080 maptiler/tileserver-gl`

OU

`docker run --name tileserver-gl -d --init --restart=unless-stopped   -m 32g   --memory-swap=36g   --memory-reservation=24g   --cpus=10   --ulimit nofile=65536:65536   --pids-limit=400   -e NODE_ENV=production   -e NODE_OPTIONS="--max-old-space-size=28672"   -e LIBGL_ALWAYS_SOFTWARE=1   -e UV_THREADPOOL_SIZE=10   -v /var/data:/data   -v ~/.aws/credentials:/home/node/.aws/credentials:ro   -p 8080:8080   maptiler/tileserver-gl   --fetch-timeout 20000   --public_url https://maps.utagawavtt.com`

To remove the old image (optional)

`sudo docker image prune`