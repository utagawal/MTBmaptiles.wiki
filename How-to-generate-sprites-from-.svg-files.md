1. Download "Spritezero"'s docker image : 
```bash
git clone https://github.com/macteo/spritezero-docker.git
```
2. Make `data/_svg``directory :
```bash
mkdir -p ./data/_svg
```
3. Put your .svg files into `./data/_svg`
4. Run the next command. Do not forget to replace **SPRITES** with the sprite name you gave in style.json (i.e: _utagawavtt_):
```bash
docker run -it -e THEME=utagawavtt -v ${PWD}/data:/data dolomate/spritezero
```
5. Move all the png and json files inside the tileserver-gl sprites directory
6. Reload tileserver-gl