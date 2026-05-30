# shaders.com extraction workflow

shaders.com is a shader design tool using Nuxt.js + Three.js r183 TSL + Supabase.

## Identifying features

- URL: `shaders.com/collection/{slug}/{presetId}` or `shaders.com/preset/{id}`
- Canvas: `data-renderer="shaders"` + `data-engine="three.js r183"`
- Nuxt.js (`_nuxt/` path)
- Clerk certification
- Supabase storage (`data.shaders.com/storage/v1/`)

## Key architectural differences

Completely different from Unicorn Studio:
- **Not using GLSL** — uses the Three.js TSL (Three Shader Language) node system
- **87 component types** — each with its own TSL `fragmentNode` function
- **Definition data is XOR + base64 encoded**
- **Components can be nested** — tree structure (the children of Glass are its internal effects)

## Data acquisition

### API endpoint

```bash
# Collection variants (with encoding definitions) - public, no authentication required
curl -s "https://shaders.com/api/collections/{slug}/{variantId}"

# Preview API (including encoding definition + watermark injection)
curl -s "https://shaders.com/api/preview/preset/{presetId}"

# Nuxt payload (metadata only, no shader definition)
curl -s "https://shaders.com/collection/{slug}/{id}/_payload.json"
```

### Define decoding

The definition uses XOR + base64 encoding, with two sets of keys:

1. **Website API** (`/api/collections/`):
   - Obfuscated key: `a5e7244ad0973f07e10285bfa75ddbe4` (from Nuxt runtime config)
   - Use shortcodes for component/property names (`C52`=Plasma, `p06`=angle, etc.)
   - Decoding: `JSON.parse(XOR(base64decode(encoded), keyBytes))`
   - Then the code→name mapping table is needed to restore the readable name

2. **Preview API** (`/api/preview/`):
   - Key: `shaders-preview-key`
   - Use human-readable property names (no mapping required)
   - Note: Watermark `ImageTexture` component will be injected

### Code mapping table

87 components are alphabetically numbered `C00-C86`, and 233 properties are alphabetically numbered `p00-p232`.
The mapping table can be extracted from the JS bundle.

## Known Traps

### Y-axis flip (recurring!)

**SDF Texture and UV Coordinate Systematic Y Flip** — Confirmed on multiple extracts:

The SDF binary (`.bin`) from shaders.com uses the **image coordinate system** (Y=0 at the top),
And the WebGL texture coordinate Y=0 is at the bottom. Direct loading causes the shape to flip upside down.

```glsl
// Error: Use shapeUV sampling directly
float sdf = texture(tSDF, shapeUV).r;

// Correct: Flip Y
vec2 sdfUV = vec2(shapeUV.x, 1.0 - shapeUV.y);
float sdf = texture(tSDF, sdfUV).r;

// Note: the Y component of the gradient also needs to be inverted
float dSdy = -(texture(tSDF, sdfUV - vec2(0, eps)).r - sdf) / eps;
```

Likewise, `center.y` in the component definition uses DOM coordinates (Y=0 at the top),
Need to flip in Glass shader: `center.y = 1.0 - center.y`.

### SDF binary format

- Format: 512×512 Float32 single channel (1,048,576 bytes = 512² × 4)
- Value range: signed distance, negative value = inside, positive value = outside (such as [-0.065, 0.486])
- **No remapping required** (don't do `*2-1`), use the original value directly
- Requires `OES_texture_float_linear` extension to do linear filtering
- WebGL2 loading: `gl.texImage2D(gl.TEXTURE_2D, 0, gl.R32F, 512, 512, 0, gl.RED, gl.FLOAT, data)`

## Component type quick check

| Category | Component | Complexity |
|------|------|--------|
| Textures | Plasma, Godrays, SimplexNoise, LinearGradient, RadialGradient | Medium |
| Shape | Glass, Blob, Circle, Ring, Star, RoundedRect, Polygon | High (Glass is the most complex) |
| Distortion | WaveDistortion, ChromaticAberration, Liquify, Twirl, Bulge | Low-Medium |
| Stylized | FilmGrain, Halftone, Ascii, Dither, Glow, Bloom | Low-Medium |
| Post-processing | Blur, ProgressiveBlur, BrightnessContrast, HueShift | Low |

## Rendering pipeline

```
Three.js r183 TSL renderer
├─ Try WebGPU first, downgrade to WebGL
├─ Orthographic camera + single full screen quad
├─ Component tree is synthesized from bottom to top
├─ Components with children use RTT (render-to-texture) to capture child content
├─ blend mode uses custom blending function
└─ The Glass component is the most complex: SDF Evaluation → Gradient Normal → Refraction → Chromatic Aberration → Blur → Shading → Specular → Fresnel → Compositing
```

## Migration strategy

1. **TSL cannot be copied directly** — needs to be translated into GLSL
2. **Extract TSL `fragmentNode`** from JS bundle → Deobfuscate → Translate to GLSL
3. **Component tree → multi-pass FBO pipeline**
4. **SDF textures require Y-flip** (see gotcha above)
5. **Glass component has many parameters** (20+), and each value needs to be accurately matched

## Color space processing (key)

The Three.js renderer from shaders.com works entirely in **linear space**:
- hex colors in component definitions (e.g. `#2c2c42`) are **sRGB** values
- TSL's `color()` function automatically converts sRGB→linear
- All intermediate FBOs store linear values
- Finally, the renderer performs linear→sRGB output encoding

When transplanting:
```glsl
// 1. When defining color: sRGB hex → linear
vec3 colorA = pow(vec3(0.173, 0.173, 0.259), vec3(2.2)); // #2c2c42

// 2. Intermediate pass: All calculations are done in linear space, no gamma is performed
// 3. Final output pass (only once): linear → sRGB
fragColor = vec4(pow(color.rgb, vec3(1.0/2.2)), color.a);
```

**Common Mistake**: Performing gamma correction in the middle pass causes subsequent passes to accumulate highlights/Fresnel in the wrong space.

## Parameter precise alignment principle

**Manual parameter adjustment is absolutely prohibited**. All parameters must exactly match the formulas and multipliers in the TSL translation:

```
TSL raw multiplier → GLSL value that must be used
aberration * 0.06 → cannot be changed to 0.12
fresnelSoftness * 0.06 → cannot be changed to 0.12
fresnel (0.17) → cannot be changed to 0.4
SDF gradient eps = 0.01 → cannot be changed to 0.005
```

If the visuals don't match, you should check:
1. Is the color space correct (sRGB/linear confusion is the most common reason)
2. Differences in noise function implementation (Perlin implementation vs `mx_noise_float`)
3. Is the time base correct?
4. Whether the FBO pipeline sequence matches the component tree

**Don't** modify the multiplier to "compensate" for visual differences - this will break under other parameter configurations.

## TSL time agreement

`timerLocal(speed)` = increment `speed` units per second. When porting: `uTime = seconds * speed`.

Then the shader internally multiplies its own coefficients:
| component | speed parameter | shader internal multiplier | actual speed/second |
|------|-----------|----------------|------------|
| Plasma | 2 | × 0.125 | 0.25 |
| Godrays | 0.7 | × 0.2 | 0.14 |
| WaveDistortion | 0.8 | × 0.5 | 0.4 |
| FilmGrain | — | No time (static) | 0 |

## TSL→GLSL identifier mapping (SPCVwBqR.js)

Commonly used mappings (changes with the build version and needs to be dynamically extracted):

| local name | TSL function | GLSL |
|--------|---------|------|
| C / z | vec4() | vec4 |
| x / D | vec2() | vec2 |
| q / N | vec3() | vec3 |
| P / J | resolution | u_resolution |
|A/$|uv|vUv|
| se / Oe | sin() | sin() |
| W / I | cos() | cos() |
| ne | mix() | mix() |
| D | smoothstep() | smoothstep() |
| fe | clamp() | clamp() |
| ar | mx_noise_float() | perlinNoise3D() |
| dr / Gt | timerLocal() | u_time × speed |
| Me / wt | rtt() | FBO pass |
| Ce | renderOutput() | fragColor |