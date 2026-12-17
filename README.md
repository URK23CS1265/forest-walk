# Forest Walk

My portfolio as a walk through a moonlit forest and up a mountain. Scroll to walk, drag to look around, and click a cedar board to read that chapter.

**Live:** https://kiruthika-forest-walk.vercel.app/

## How I built it

- **Blender** for the forest, the trail, the mountain and the cedar boards.
- **Unreal Engine** for the cinematic sequence.
- **WebGL 2** to run the scene in the browser, with no plug-ins.
- **Claude** and **ChatGPT (Astra 6.3)** as my AI pair-programmers: we wrote the code, the shaders and the build scripts together.

## About this repository

This repository contains the packaged site. You can deploy it directly to Vercel without a build step.

## Preview locally

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [Forest Walk](http://127.0.0.1:8000/) in a browser with WebGL 2 enabled. Keep the terminal open while you explore. Press Ctrl+C in the terminal to stop the server.
