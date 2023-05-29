When a new version is available, stop the current docker, pull the new image, and start the docker.

`sudo docker stop tileserver-gl`

`sudo docker pull maptiler/tileserver-gl:latest`

`sudo docker rm tileserver-gl`

`sudo docker run --name tileserver-gl -d  -m 16GB -rm --restart unless-stopped -it -v /var/data:/data -p 8080:8080 maptiler/tileserver-gl`

To remove the old image (optional)

`sudo docker image prune`