1. Download "Spritezero"'s docker image : 
```bash
git clone https://github.com/macteo/spritezero-docker.git
```
2. Put your .svg files (old and new) into `/var/data/sprites/utagawavtt/_svg`
4. Run the next command :
```bash
sudo docker run -it -e FOLDER=utagawavtt/_svg -e THEME=utagawavtt -v /var/data:/data dolomate/spritezero
```
6. Reload tileserver-gl