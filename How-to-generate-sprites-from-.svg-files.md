1. Download "Spritezero"'s docker image : 
```bash
git clone https://github.com/macteo/spritezero-docker.git
```
2. Put your .svg files (old and new) into `/var/data/sprites/utagawavtt/_svg`
4. Run the next command. Do not forget to replace **SPRITES** with the sprite name you gave in style.json (i.e: _utagawavtt_):
```bash
docker run -it -e FOLDER=utagawavtt/_svg -e THEME=utagawavtt -v /var/data:/data dolomate/spritezero
```
5. Move all the png and json files inside the tileserver-gl sprites directory
6. Reload tileserver-gl