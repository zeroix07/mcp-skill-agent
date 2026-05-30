# Migration strategy

## Frame selection

```
Pure 2D Canvas (getContext('2d'), no WebGL)?
├─ YES → Vanilla JS (zero dependencies, see below § 2D Canvas)
└─ NO → Pure 2D full-screen shader / post-processing?
         ├─ YES → Native WebGL2 (zero dependencies)
         └─ NO → Involving 3D / PBR / GPGPU / onBeforeCompile?
                  ├─ YES → Keep original framework (CDN importmap)
                  └─ Unsure → Use the original framework first, then evaluate in Phase 6
```

## Native WebGL project structure

```
<name>/
├── index.html # <canvas>
├── js/
│ ├── main.js # WebGL2 initialization + multi-pass rendering loop
│ └── shaders/ # .glsl.js（export const fragmentShader）
└── README.md
```

- `canvas.getContext('webgl2')` + `#version 300 es` (`in`/`out`, `texture()`)
- Use framebuffer + texture attachment for multiple passes
- `requestAnimationFrame` driver

## Three.js project structure

```
<name>/
├── index.html # importmap CDN
├── js/
│ ├── main.js # scene/camera/renderer + RTT pipeline
│ └── shaders/ # .glsl.js
└── README.md
```

- `RawShaderMaterial` + `glslVersion: THREE.GLSL3`
- `WebGLRenderTarget` do long pass
- CDN importmap, zero installation

CDN template:
```html
<script type="importmap">
{ "imports": { "three": "https://cdn.jsdelivr.net/npm/three@0.183.0/build/three.module.js" } }
</script>
```

Verification: `curl -sI '<url>' | head -3`

## Key points for multi-layer synthesis scene transplantation

Scenes extracted from no-code tools like Unicorn Studio/curtains.js often have complex FBO chains. Here are common pitfalls and correct practices:

### 1. Understand the parent-child relationship between parentLayer and effects

In Unicorn Studio:
- The `effects[]` array of **Element layer** (shape/text/image) stores the UUID of the sub-effect
- The `parentLayer` field of **Effect layer** points to the UUID of the parent element
- Sub-effects are rendered sequentially in the order of the effects array, and each pass reads the FBO of the previous pass.

This chained FBO structure must be restored during transplantation and cannot simply be merged into one pass.

### 2. Transparent background with showBg=0

`showBg=0` means the shader outputs `vec4(0)` (fully transparent) in areas where geometry is missed.
This is not "black", but **transparent**, which will reveal the underlying layer when compositing later.

```glsl
// Correct: showBg=0 → transparent
if (hit < 0.5) { fragColor = vec4(0.0); return; }

// Error: Output black (will cover the layer below)
if (hit < 0.5) { fragColor = vec4(0.0, 0.0, 0.0, 1.0); return; }
```

When transplanting, you must use an alpha composite pass (`fg + bg * (1 - fg.a)`) to overlay the result to the underlying layer.

### 3. Synthesis method of text/picture elements

The Element layer (text/image) needs to be rendered with Canvas 2D and then uploaded to WebGL as a texture.
**The synthesis method determines the visual effect**:

```glsl
// Error: alpha-over coverage (lost background texture)
fragColor = mix(bg, vec4(txt.rgb, 1.0), txt.a);

// Error: additive (saturated to white, color change lost)
fragColor = vec4(bg.rgb + txt.rgb * txt.a, 1.0);

// Correct: brightness amplification (preserving color texture changes of background noise)
fragColor = vec4(bg.rgb * mix(1.0, amplifyFactor, txt.a), 1.0);
```

**Principle**: The text elements in the original scene are superimposed on the noise layer. After glyph dither,
The character color is taken from the pixel color at that location. If the text area is flat and solid, the ASCII characters are solid.
Using the brightness amplification method, the hue ratio of the noise is completely retained (purple: cyan: dark are amplified by the same coefficient),
The characters after glyph dither have color changes with noise texture.

### 4. Repeat effect example

The same effect (such as noiseFill) may appear multiple times in the scene: once as a separate layer for the background,
Once as a sub-effect of a shape group. Parameters may be the same but in different positions in the pipeline,
The output of the sub-effect is processed by subsequent effects (such as SDF Refraction) to produce a different look.

### 5. Glyph Atlas Compatibility

base64 embedded PNG glyph atlas reported by `texImage2D` in some browsers/WebGL environments
`INVALID_VALUE: bad image data`. It is recommended to use Canvas 2D for dynamic generation.

### 6. Color space consistency (the most common source of visual bias)

Tools such as Three.js / shaders.com work entirely in **linear space**. When porting to native WebGL:

```
Wrong approach (each pass has independent gamma):
  Pass1: output pow(linear, 1/2.2) ← sRGB
  Pass2: Read in sRGB + calculate highlight (linear) + output pow(result, 1/2.2) ← Confusion!

Correct approach (the whole process is linear, the last gamma):
  Pass1~N: Output all linear values
  Final: pow(linear, 1/2.2) ← The only sRGB encoding
```

hex color definition → `pow(srgb, 2.2)` converted to linear → full linear calculation → final `pow(linear, 1/2.2)` output.

### 7. Principle of precise parameter alignment

**It is absolutely prohibited to manually adjust parameters to "compensate" for visual differences**. All formula multipliers must be exactly the same as the original code.
If the effect is incorrect, root causes such as color space, noise implementation, and time base should be investigated instead of changing the multiplier.
Manual parameter tuning may look better under the current configuration, but will break down under other parameter combinations.

## 2D Canvas

One file per effect, export `create<Name>Effect(container)` → `{ destroy }`. Multiple effects use `main.js` to manage switching.

### Performance requirements

- `IntersectionObserver` + `visibilitychange` — stop RAF when invisible
- DPR upper limit `Math.min(devicePixelRatio, 2)`
- Off-screen Canvas cache is used for post-processing, and static content is only reconstructed when resized
- Use `Float32Array` for large amounts of particle data

## General specifications

- ES Module (`import`/`export`)
- Replace minified variable names with meaningful names
- README includes effect description, technical principles, and adjustable parameters

## Phase 6: Simplifying Assessment

**Trigger**: After the transplant is completed, self-verify that the effect is correct. **Propose rather than automate** — This is the only step in the process that requires user decision-making.

```
Just used RawShaderMaterial + WebGLRenderTarget + fullscreen quad?
├─ → Can be simplified to native WebGL2 (reduced by ~600KB)
Use PBR / onBeforeCompile / 3D scene?
├─ → Not simplified
Not sure?
└─ → Not proposed
```