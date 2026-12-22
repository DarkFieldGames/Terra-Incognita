# LD38
Game for LD38

## Play in your web browser

You need Python 3.7 or newer, and Unity 2022.3.62f3 with WebGL Build Support and an activated licence. Set `UNITY` to the editor program if Unity Hub did not install it. The project is upgraded in a copy, so this checkout stays on Unity 5.6. The browser version has no music.

```sh
python3 play_local.py
```

Your browser opens the game. Press Ctrl+C in the terminal to stop it. The first run builds the browser version into `web/`. Later runs start straight away.

**Controls:** Click a resource, then left-click the sphere to build. Right-click orbits. The wheel zooms.

To build the browser version again, run `make web`. `make play` does the same as `play_local.py`. To use another port, add `--port 9000`.
