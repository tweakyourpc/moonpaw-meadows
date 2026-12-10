# Moonpaw Meadows: The Last Moon-Cat

![Moonpaw Meadows hero](assets/hero.jpg)

A 3D storybook adventure that runs in the browser (WebGL2). You play Luma, the last moon-cat.

**Play:** https://tweakyourpc.github.io/moonpaw-meadows/v3/moonpaw-meadows-3d.html#4242

Landing page: https://tweakyourpc.github.io/moonpaw-meadows/

## Layout

- `index.html`: landing page
- `assets/hero.png`, `assets/hero.jpg`: hero graphic (Cycles render of the game's own Blender characters)
- `assets/og.jpg`: link preview image
- `v3/moonpaw-meadows-3d.html`: the game (one self-contained HTML file)
- `v3/models/*.moon`: the ten Blender characters, loaded by the game from `models/` relative to the page

The game must be served over HTTP. If you open the HTML as a local file, the browser blocks the model downloads. Saves use the browser key `moonpaw3d-v3:<seed>`. Add `&fresh=1` to the URL to restart.
