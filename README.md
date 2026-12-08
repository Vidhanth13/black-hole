# black-hole

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Three.js](https://img.shields.io/badge/Three.js-r160-000000?logo=three.js&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-GLSL-990000?logo=webgl&logoColor=white)
![No build step](https://img.shields.io/badge/build-none%20·%20open%20the%20file-success)

**A black hole in the browser, built two ways.** No frameworks, no build step: open an HTML file and it runs. Same subject, two completely different approaches to faking the physics.

<p align="center">
  <img src="media/blackhole-2.png"        width="45%" alt="Accretion disk of orbiting particles">
  <img src="media/blackhole_shader-1.png" width="45%" alt="Per-pixel GLSL black hole with gravitational lensing">
</p>

<p align="center"><em>left: particle accretion disk (Three.js) · right: per-pixel GLSL</em></p>

## Two takes

| | `blackhole.html` | `blackhole_shader.html` |
|---|---|---|
| **Approach** | a 3D accretion disk made of orbiting particles | the whole thing computed per-pixel in a fragment shader |
| **How** | thousands of particles on fake-Kepler orbits (inner rings spin faster, speed ~ 1/√r) | ray-marched light bending, Doppler shift and procedural gas, all in GLSL |
| **Feel** | glowing, granular, physical | smooth, cinematic, light warping around the hole |
| **Deps** | Three.js via CDN import-map | Three.js shell, but the image is 100% shader |

## The idea

Real black holes bend the light of their own accretion disk around in front of them (the *Interstellar* look). The shader version fakes that gravitational lensing by warping the ray direction near the event horizon, then adds a Doppler tint so the side spinning toward you reads hotter. The particle version takes the opposite route: no shader tricks, just a lot of points on orbits, with the inner ones moving faster so the disk shears the way a real one would.

## Run it

Just open the file:

```bash
start blackhole.html          # Windows
open blackhole_shader.html    # macOS
```

Or serve the folder:

```bash
python -m http.server 8000    # then visit http://localhost:8000
```

Drag to orbit, scroll to zoom.

## License

MIT — see [LICENSE](LICENSE).
