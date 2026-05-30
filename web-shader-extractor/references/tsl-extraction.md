# Three.js TSL identification and reconstruction

The TSL (Three Shading Language) of Three.js r170+ uses a JS function call chain to assemble the shader node graph, and compiles it into GLSL at runtime.

## Identify signals

1. Bundle has a lot of `uniform`/`shader` but almost no `precision`/`gl_FragColor`
2. canvas `data-engine` displays r170+
3. There are `.mul()`/`.add()`/`.toVar()`/`.assign()` chain calls

## TSL → GLSL mapping

| TSL | GLSL |
|-----|------|
| `screenUV` | `gl_FragCoord.xy/resolution` |
| `viewportSize` | `uniform vec2 resolution` |
| `float()`/`vec2()`/`vec3()`/`vec4()` | Same name (but it is a JS function in TSL) |
| `.mul()`/`.add()`/`.sub()`/`.div()` | `*`/`+`/`-`/`/` |
| `sin()`/`cos()`/`mix()`/`smoothstep()` | Same name |
| `clamp()`/`abs()`/`fract()`/`floor()` | Same name |
| `pow()`/`exp()`/`sqrt()`/`dot()`/`length()` | Same name |
| `Fn()` | shader function wrapper (inline to GLSL) |
| `uniform()` | `uniform <type> name` |
| `convertToTexture()` | RTT (multi-pass rendering) |
| `.sample(uv)` | `texture(sampler, uv)` |
| `.toVar()`/`.assign()` | Declare/assign variable variables |
| `.oneMinus()` | `1.0 - x` |

## Rebuilding steps

1. **Positioning**: Search for the `fragmentNode` attribute near the component name
2. **Mapping table**: Infer the minified → TSL function name from the import statement at the top of the bundle
   ```javascript
   import { A as screenUV, W as sin, ... } from "three-module"
   ```
3. **Translation**: chained call → GLSL expression
   ```javascript
   // TSL: screenUV.x.sub(center.x).mul(aspect)
   // GLSL: (uv.x - center.x) * aspect
   ```
4. **RTT**: `convertToTexture(childNode)` → independent pass rendering to FBO, `texture()` sampling in the main shader