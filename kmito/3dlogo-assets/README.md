# 3D logo page assets

Files for `3dlogo.html`, the standalone 3D Kmito logo you can drag and throw. The landing does not use them.

## three-3dlogo.js

A trimmed build of three.js r128 (MIT License) with only the classes `3dlogo.html` uses. How to build it again:

```
npm i three@0.128.0 esbuild@0.25.10
# entry-3dlogo.js:
#   export { DirectionalLight, ExtrudeGeometry, Group, HemisphereLight, Mesh, MeshStandardMaterial, PCFSoftShadowMap,
#     PMREMGenerator, Path, PerspectiveCamera, PlaneGeometry, Scene, ShadowMaterial, Shape, ShapeUtils, Vector2,
#     WebGLRenderer, sRGBEncoding } from 'three';
#   export { SVGLoader } from 'three/examples/jsm/loaders/SVGLoader.js';
#   export { RoomEnvironment } from 'three/examples/jsm/environments/RoomEnvironment.js';
npx esbuild entry-3dlogo.js --bundle --minify --format=iife --global-name=THREE --target=es2018 --legal-comments=none --outfile=three-3dlogo.js
```

Then put the one-line licence comment back on top. If the page starts to use another class (`THREE.Something`), add it to the entry and build again.

## planck.min.js

planck.js 1.5.1 (MIT License, Copyright Erin Catto, Ali Shakiba), a JavaScript port of Box2D: the 2D physics of the page. Copied as is from `node_modules/planck/dist/planck.min.js` (`npm i planck@1.5.1`).

## Checks

Open `3dlogo.html#debug` to get `window.kmitoLogo` (pieces, world, pixels per metre, wake) in the console.
