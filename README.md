<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# FRACTAL — 3D point-cloud fractal explorer

A browser-based 3D fractal explorer. Four structures are generated from their own rules,
not loaded from model files: a Sierpiński tetrahedron, a Menger sponge, an IFS tree and a
hollow sphere used as a control shape. Up to 200,000 points, orbit and zoom controls, a
morph between any two structures, depth and point-size controls, and a PNG export.

**Live:** https://amerkarim114-hab.github.io/Fractal-Explorer/

## Stack

- JavaScript (ES modules), no build step
- Three.js r160 for the scene, `THREE.Points` with additive blending
- WebGL through the browser's own context; a clear fallback message when WebGL is missing
- Plain CSS with custom properties for the dark and light themes
- Bilingual interface, English and Arabic, with a full right-to-left switch

## How the shapes are made

- **Sierpiński tetrahedron** — chaos game on the four corners of a tetrahedron: move halfway
  to a random corner and drop a point, repeatedly.
- **Menger sponge** — a cube divided into 27, with the middle of every face and the centre
  removed, repeated on the 20 surviving sub-cubes.
- **IFS tree** — four affine maps with fixed weights; the attractor is the tree.
- **Hollow sphere** — uniform points on a sphere, for comparing morphs.

Every point is computed in the browser at load time and again whenever depth or point count
changes.

## Run it

Open `index.html`. It is one self-contained file; the only network request is the Three.js
module from unpkg.

---

Built by Amer Karim.
