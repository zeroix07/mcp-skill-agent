# Unicorn Studio extraction workflow

Unicorn Studio (unicorn.studio) is a no-code WebGL design tool that uses curtains.js as the rendering engine and Firebase/Firestore as the backend.

## Identifying features

- URL pattern: `unicorn.studio/remix/{remixId}` or `unicorn.studio/edit/{designId}`
- Meta tag: `<meta name="ai:technical-stack" content="Vue 3, curtains.js, Firebase, JavaScript SDK">`
- Embed SDK: `unicornStudio-*.js` (~84KB embed version)
- Main application bundle: `index-*.js` (~2.1MB, including shader templates)

## Data acquisition path

### Path 1: Firestore REST API (recommended, suitable for remix)

```bash
# Firebase configuration (extracted from unicorn.studio front-end JS bundle, dynamically obtained each time it is extracted)
# How to obtain: curl -s https://www.unicorn.studio/ | grep -oP 'apiKey:"[^"]+"' | head -1
API_KEY="<Dynamic extraction from website bundle>"
PROJECT="unicorn-studio"

# Step 1: Get remix metadata (including versionId, designId, cre creator information)
curl -s "https://firestore.googleapis.com/v1/projects/$PROJECT/databases/(default)/documents/remixes/{REMIX_ID}?key=$API_KEY"

# Step 2: Get version data (including all layer definitions, parameters, texture references)
# versionId is extracted from fields.versionId.stringValue in Step 1
curl -s "https://firestore.googleapis.com/v1/projects/$PROJECT/databases/(default)/documents/versions/{VERSION_ID}?key=$API_KEY"
```

### Path 2: GCS/CDN Embed data (for published embeds)

```bash
# Non-Pro users
curl -s "https://storage.googleapis.com/unicornstudio-production/embeds/{DESIGN_ID}"

# Pro User
curl -s "https://assets.unicorn.studio/embeds/{DESIGN_ID}"
```

Embed JSON format: `{ options: {...}, layers/history: [...], modules: [...] }`
Contains `compiledFragmentShaders[]` and `compiledVertexShaders[]` (compiled GLSL).

### Path 3: Extract from page embedded JSON

Unicorn Studio is embedded using the `data-us-project` or `data-us-project-src` HTML attributes,
SDK `init()` will scan these properties and load the corresponding projects.

## Determine the data form first

Unicorn Studio has at least two common data forms:

### 1. embed/export scene

- Usually the scene JSON finally given to `addScene()`
- Often already brought `compiledFragmentShaders[]` / `compiledVertexShaders[]`
- This format can be fed directly to the embed runtime

### 2. editor/version history

- A common source is the `history` of Firestore `versions/{id}`
- This is the original layer data of the editor and cannot be fed directly to `addScene()`

If `history` is mistaken for embed scene, typical symptoms are:

- `Plane: No fragment shader provided, will use a default one`
- `Plane: No vertex shader provided, will use a default one`
- `No composite shader data for element`
- The canvas is created successfully, but the screen is completely black or only the default layer is left.

## Firestore collection structure

| Collection | Purpose | Key Fields |
|---|---|---|
| `designs` | Design metadata | creatorId, name, versionId, hasEmbed |
| `versions` | Version data (core) | history[], options |
| `remixes` | Remixable designs | designId, versionId, creatorId, thumbnail |

## Version data structure

Firestore REST return format is wrapped with `{stringValue, integerValue, arrayValue, mapValue, ...}` and needs to be parsed recursively.

Each element in the `history` array is a layer:

```
layerType: "effect" | "text" | "image" | "model" | "shape"
type: effect type (gradient, noiseFill, sdf_shape, glyphDither, bloomFast, ...)
```

### Layer parameters (common)

- `pos`, `scale`, `speed`, `opacity`, `blendMode`
- `trackMouse`, `trackAxes`, `mouseMomentum`
- `parentLayer`: UUID or false (associated with parent element)
- `breakpoints[]`: Responsive breakpoint configuration
- `states`: appear/scroll/hover/mousemove animation
- `customFragmentShaders[]`, `customVertexShaders[]` (usually empty, when using built-in effects)

## Correct initialization strategy

If you get Firestore `version/history`, give priority to imitating the site's own initialization link instead of copying the embed API.

Typical calling sequence:

1. `unpackageHistory()` or `unpackVersion()`
2. `createFontScript()`
3. `createCurtains()`
4. `handleItemPlanes()`
5. `fullRedraw()`

If there is a dedicated Remix/Preview component in the page bundle, follow it first instead of just looking at the public UMD/SDK documentation.

### Resource localization

- image/font/texture try to download it locally
- `src` and `fontCSS.src` in `history` should be changed to local paths
- Some object fields may be maps of numerical keys, which must be organized into arrays before implementation.

### Effect type-specific parameters

| Effect | Key Parameters |
|---|---|
| gradient | fill[], stops[], gradientType, gradientAngle, wrap |
| noiseFill | noiseType, turbulence, color1, color2, colorPhase, chroma, direction |
| sdf_shape | shape(0-22), refraction, extrude, smoothing, axis, animationDirection, lightPosition |
| glyphDither | characters, glyphSet, scale, gamma, monochrome, texture(sprite atlas) |
| bloomFast | amount, intensity, exposure, tint |

## Shader code extraction

**Key Findings**: The Embed SDK (~84KB) does not contain GLSL shader code. The Shader template is in the main application bundle (~2.1MB) and is stored in embed JSON after being processed by the 7-step compilation pipeline.

### Shader’s location in the App Bundle

Shader templates are string literals, identified by variable names:

```
effectname → variablename
glyphDither → X$ (fragment)
noiseFill → WY (fragment)
sdf_shape → XY (fragment)
gradient → eX (fragment)
bloomFast → Hj (fragment)
universal vertex → ye (vertex)
gradient vertex → ko (vertex)
composite fragment → Uz (composite fragment)
composite vertex → Nz (composite vertex)
```

Note: The variable name will change with the build version, so you need to search for key features.

### Template variables

The Shader template contains `${variable}` placeholders, which are replaced during compilation:

| variable | content |
|---|---|
| `${fe}` | mask related uniform declaration |
| `${Vt}` | Layer mixing auxiliary functions (applyLayerMix, applyLayerMixAlpha, applyLayerMixClip) |
| `${gt}` | PCG hash / random number function (pcg2d, randFibo) |
| `${ht}` | Mixing mode function (17 modes: Normal, Add, Multiply, Screen, Overlay, ...) |
| `${pe("var")}` | mask application + fragColor output |
| `${wf}` | BCC noise derivatives (OpenSimplex2S) |
| `${Aa}` | Perlin noise function |
| `${yr}` | deband jitter function |
| `${cm}` | Gradient color/stop point uniform statement |
| `${xz}` | Gaussian weight function (bloom blur) |

### Compilation pipeline

```
1. Fz(): replace uniform value with constant
2. Dz(): handles the number of gradient colors (switch case clipping)
3. Mz(): Evaluate constant switch (dead code elimination)
4. Rz(): Handle #ifelseopen/#ifelseclose blocks (conditional compilation)
5. Iz(): Remove unused functions
6. Cz(): Remove unused uniform declaration
7. Bp(): Remove comments and normalize whitespace
```

## Rendering pipeline (core, must be restored correctly when transplanting)

```
curtains.js WebGL2 renderer
├─Each effect layer = one Plane + independent FBO
├─ Layers are rendered in a linear chain according to renderOrder, and each plane reads the previous FBO as uTexture
├─ Element (shape/text/image) + sub-effects form render group:
│ 1. Element’s own plane is rendered first → FBO_elem
│ 2. The sub-effects are rendered sequentially in the order of the effects array → FBO_child1, FBO_child2, ...
│ 3. Composite plane final rendering: alpha-blend sub-effect output to background scene
├─ Independent post-processing effect (parentLayer=false) to process the global scene
└─ The last plane is output directly to canvas (no FBO)
```

### Element + FBO chain of sub-effects (key)

```
Take shape group (sdf + noise) as an example:

FBO_before ─────────────────────────────────────────┐
                                                     │
Shape itself plane → FBO_shape (rendering basic geometry) │
    ↓ │
Child noiseFill → FBO_noise (uBgTexture = FBO_shape) │
    ↓ │
Child sdf_shape → FBO_sdf (uTexture = FBO_noise) │
    ↓ (showBg=0: outside shape = vec4(0) transparent) │
    ↓ │
Composite plane → FBO_result │
    uTexture = FBO_sdf (last sub-effect output) │
    uBgTexture = FBO_before (scene before element) ←─────┘
    output = alpha_blend(fg, bg) = fg + bg * (1 - fg.a)
```

### Sub-effect association mechanism

```js
// Element's effects array → parentLayer UUID list of child effects
shape.effects = ["e270a7cd-...", "fb591190-..."]

// Each child effect refers to the UUID of the parent element
noiseFill.parentLayer = "e270a7cd-..." // effects[0]
sdf_shape.parentLayer = "fb591190-..." // effects[1]

// Search sub-effects in embed SDK:
getChildEffectItems() {
    return this.effects.map(uuid =>
        state.layers.find(l => l.parentLayer === uuid)
    ).filter(Boolean)
}
```

### uTime time base (key trap)

In Embed SDK, `uTime` is not the number of seconds, but is accumulated frame by frame:
```js
// In setEffectPlaneUniforms():
t.uniforms.time.value += speed * 60 / this.fps;
```

At 60fps: `uTime += speed` per frame. After 1 second `uTime = speed × 60`.

| Effect layer | speed | uTime after 1 second |
|--------|-------|-------------|
| noiseFill | 0.25 | 15 |
| sdf_shape | 0.5 | 30 |
| gradient | 0.25 | 15 |

**Must be multiplied by `speed × 60`** when transplanting, otherwise the animation will be 15-60 times slower:
```js
// Correct:
uni1f(prog, 'uTime', elapsedSeconds * speed * 60);
// Error:
uni1f(prog, 'uTime', elapsedSeconds);
```

### The key role of showBg parameter

- `showBg=0`: Output `vec4(0)` when the ray misses the geometry **Transparent** (not black!)
- `showBg=1`: Sample `uTexture/uBgTexture` when the light misses (show background content)

**showBg=0 is the most common pitfall when porting**: if `vec4(0,0,0,1)` is output incorrectly as opaque black,
The composite alpha blend will be overwritten rather than see through the underlying layer. Must ensure alpha=0.

## Migration strategy

1. **Pure 2D post-processing effects** (glyphDither, bloomFast): native WebGL2 full-screen quad
2. **Generative effect** (noiseFill, gradient): native WebGL2
3. **3D SDF** (sdf_shape): native WebGL2 raymarching
4. **Complex scene** (multi-layer synthesis): requires multi-pass FBO pipeline
5. **Text Layer**: Canvas 2D render text → Upload as texture to WebGL

## Playwright Verification

Playwright's default headless environment may not have WebGL available. When the following symptoms appear, suspect the environment first, and do not immediately doubt the extraction logic:

- `Renderer: WebGL context could not be created`
- `0 canvas(es) found`
- `Error creating Curtains instance`
- Screenshot pure black

Then use `swiftshader` and verify again:

```bash
--use-angle=swiftshader
--use-gl=angle
--enable-unsafe-swiftshader
--ignore-gpu-blocklist
```

Recommended verification sequence:

1. Check the console to see whether it is a shader/runtime error or a WebGL context creation failure.
2. Check whether `canvas` is actually generated in the DOM
3. Use `swiftshader` to take screenshots
4. Compare the composition with the original site thumbnail or first screen screenshot

### Glyph Atlas generation

The original glyph atlas is base64 PNG (has cross-browser compatibility issues).
It is recommended to use Canvas 2D to dynamically generate:

```js
function createGlyphAtlas(chars, size = 40) {
  const canvas = document.createElement('canvas');
  canvas.width = size * chars.length;
  canvas.height = size;
  const ctx = canvas.getContext('2d');
  ctx.fillStyle = '#000';
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = '#fff';
  ctx.font = `bold ${size * 0.8}px monospace`;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  for (let i = 0; i < chars.length; i++) {
    ctx.fillText(chars[i], size * i + size / 2, size / 2);
  }
  return canvas; // → gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, canvas)
}
```

## Cloud Functions endpoint

All located at `https://us-central1-unicorn-studio.cloudfunctions.net/`:
- `publishEmbedTest` — publish/update embed (authentication required)
- `getUserIdByUsername` — username→userId
- `handleVideos/handleModels/handleImages` — resource handling
- `generateImprovedMSDF` — MSDF text rendering
- `generateDepthMap` — Depth map generation
- `copyRemixAssets` — remix asset copy

## Example: Complete extraction process

```bash
# 1. Extract remix ID from URL
REMIX_ID="QZxhNFb1X1OaUqaJLT9S"

# 2. Get remix metadata
curl -s "https://firestore.googleapis.com/v1/projects/unicorn-studio/databases/(default)/documents/remixes/$REMIX_ID?key=$API_KEY" > remix.json

# 3. Extract versionId
VERSION_ID=$(python3 -c "import json; print(json.load(open('remix.json'))['fields']['versionId']['stringValue'])")

# 4. Get version data
curl -s "https://firestore.googleapis.com/v1/projects/unicorn-studio/databases/(default)/documents/versions/$VERSION_ID?key=$API_KEY" > version.json

# 5. Parse layers and parameters in version data → Recursively parse Firestore REST format with Python/Node

# 6. Extract the shader template corresponding to the effect type from the app bundle
curl -s "https://www.unicorn.studio/assets/index-*.js" > app-bundle.js
# Search effect type name to locate shader code

# 7. Combine parameters + shader template → Build independent WebGL2 project
```