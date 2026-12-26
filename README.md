# Haath Ka Jaadu

Ghosts walk up the path. Each one is afraid of a hand shape. Make it at your camera and the spell flies.

**Play it: https://shineyrbl-byte.github.io/haath-ka-jaadu/**

![Haath Ka Jaadu](screenshot.png)

## How to play

- One finger casts fire, two cast ice, first and little finger cast lightning, a fist throws a rock, and an open hand raises a shield.
- Point your hand left or right to aim. The wrong spell makes a ghost faster.
- No camera? Use the buttons or keys 1 to 5.

## How it works

- Google’s MediaPipe hand model finds 21 points on your hand, inside your browser. The picture never leaves your device.
- The rules that turn those points into shapes are in `logic.js`. They use angles between bones, so distance, tilt, and left or right hand do not matter.
- A shape has to be held for a moment before it counts, so moving between shapes does not cast by accident.
- The first time you use the camera, the page downloads the model (about 8 MB) from Google’s and jsDelivr’s servers.

## Run it

Plain HTML, CSS and JavaScript. There is nothing to install or build.

```
npm run dev    # http://localhost:4190
npm test       # checks the rules
```
