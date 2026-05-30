#Frame recognition features

## Three.js

**Unobfuscated**: `THREE.`, `WebGLRenderer`, `ShaderMaterial`, `BufferGeometry`

**After obfuscation** (inferred via construction parameters):

| Calling Pattern | Primitive Class |
|---------|--------|
| `new X({canvas, antialias, alpha})` | `WebGLRenderer` |
| `new X(fov, aspect, near, far)` — 4 numbers | `PerspectiveCamera` |
| `new X(-1, 1, 1, -1, 0, 1)` — 6 parameters | `OrthographicCamera` |
| `new X(w, h, {wrapS, minFilter})` | `WebGLRenderTarget` |
| `new X(data, w, h, format, type)` — Float32Array | `DataTexture` |
| `new X(2, 2)` as geometry | `PlaneGeometry` |
| `new X({uniforms, vertexShader, fragmentShader})` | `ShaderMaterial` |
| `X.getElapsedTime()` | `Clock` |

**Constant**: `ClampToEdgeWrapping`, `NearestFilter`, `RGBAFormat`, `FloatType`, `DoubleSide`

## 2D Canvas

When `dataEngine: null`, use `getContext('2d')` to distinguish whether + `createShader`/`shaderSource`:
- With `getContext('2d')`, no WebGL calls → Pure 2D Canvas
- Has WebGL calls → Raw WebGL / PixiJS

## Raw WebGL

```javascript
gl.createShader / gl.shaderSource / gl.compileShader / gl.createProgram
gl.bindBuffer / gl.bindFramebuffer / gl.drawArrays
```

## PixiJS

`PIXI.Application`, `PIXI.Filter`, `new PIXI.Filter(vertSrc, fragSrc, uniforms)`

## Babylon.js

`BABYLON.Engine`, `BABYLON.ShaderMaterial`, `BABYLON.Effect.ShadersStore`

## GPGPU mode

Two `WebGLRenderTarget` (ping-pong) + `OrthographicCamera(-1,1,1,-1,0,1)` + `PlaneGeometry(2,2)` + `DataTexture` initial position + `setRenderTarget` loop

## Common noise

| function | type |
|------|------|
| `snoise` | Simplex noise (Ashima) |
| `cnoise` | Classic Perlin |
| `cellular` | Worley/Voronoi |
| `fbm` | Fractal Brownian Motion |