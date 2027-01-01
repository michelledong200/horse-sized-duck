# One horse-sized duck vs 100 duck-sized horses

A 3D browser brawler that settles the question. You are the duck. The horses swarm you, climb you and pin you. Knock out all 100.

**Play it: https://michelledong200.github.io/horse-sized-duck/**

Runs in any modern browser with WebGL, on desktop or phone. Nothing to install.

## Controls

| Input | Move |
|---|---|
| WASD + mouse | Move and look |
| Shift | Charge |
| Click or J | Slap, slap, peck |
| Space | Leap slam (mash it to break out of a dogpile) |
| E or right click | Grab a horse, then throw it |
| Q | Giant quack, once the thin line under your health is full |
| P / M | Pause / mute |

Phones get a thumbstick and buttons.

## How it works

Everything is in `index.html`, with no build step. The only library is [three.js](https://threejs.org), loaded from a CDN. There are no model, image or sound files:

- **Duck and horses** are sculpted from signed distance fields and turned into meshes when the page loads. The duck is then covered in several thousand individual feathers.
- **100 horses** each run their own behaviour (circle, charge, climb on, get flung, get up) and are drawn in one instanced call, with the gallop computed in the vertex shader.
- **Grass** is about 30,000 wind-blown tufts that follow the camera. Slams tear it up permanently by painting into a ground mask.
- **Cinematic look** comes from dappled canopy light, dust, slow motion, motion blur, bloom and a film grade.
- **Sound** is synthesised with Web Audio, quacks included.

## Run it locally

```
python3 -m http.server
```

Then open http://localhost:8000.
