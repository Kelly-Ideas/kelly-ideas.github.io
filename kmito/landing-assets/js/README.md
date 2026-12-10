# three-lite.js

A trimmed build of three.js r128 (MIT License) with only the classes the landing hero (the calendar dial) uses. It is the same version the page loaded from cdnjs before, so the dial looks the same. It is served from this site and loaded with `defer`, so it no longer blocks the page.

How to build it again:

```
npm init -y
npm i three@0.128.0 esbuild@0.25.10
# entry.js:
#   export { BufferAttribute, BufferGeometry, CanvasTexture, CircleGeometry, Clock, Group, LinearFilter,
#     LinearMipmapLinearFilter, Mesh, MeshBasicMaterial, NormalBlending, OrthographicCamera, PerspectiveCamera,
#     PlaneGeometry, Points, Raycaster, Scene, ShaderMaterial, Vector2, Vector3, WebGLRenderTarget,
#     WebGLRenderer } from 'three';
npx esbuild entry.js --bundle --minify --format=iife --global-name=THREE --target=es2018 --legal-comments=none --outfile=three-lite.js
```

Then put the one-line licence comment back on top. If the hero starts to use another class (`THREE.Something`), add it to `entry.js` and build again.
