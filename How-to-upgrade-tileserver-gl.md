When a new version is available, stop the current docker, pull the new image, and start the docker.

`docker stop tileserver-gl`

`docker pull maptiler/tileserver-gl:latest`

`sudo docker run --name tileserver-gl -d --restart unless-stopped -it -v /var/data:/data -p 8080:8080 maptiler/tileserver-gl`

To remove the old image (optional)

`docker image prune`