#onBeforeCompile Trap for injecting GLSL

## Scene

When using the `transmission` function of `MeshPhysicalMaterial` but need to enhance the effect (such as drei's MeshTransmissionMaterial),
Inject custom GLSL code via `material.onBeforeCompile`.

## Common pitfalls

### 1. Function signature version differences

Different versions of Three.js have different built-in function signatures:

```glsl
// r166 and before
vec4 getIBLVolumeRefraction(n, v, roughness, diffuseColor, specularColor, specularF90,
  pos, modelMatrix, viewMatrix, projectionMatrix, ior, thickness,
  attenuationColor, attenuationDistance)

// r167+ added dispersion parameter
vec4 getIBLVolumeRefraction(n, v, roughness, diffuseColor, specularColor, specularF90,
  pos, modelMatrix, viewMatrix, projectionMatrix, dispersion, ior, thickness,
  attenuationColor, attenuationDistance)
```

**The actual signature of the target version must be checked**:
```bash
curl -s "https://cdn.jsdelivr.net/npm/three@0.167.0/src/renderers/shaders/ShaderChunk/transmission_pars_fragment.glsl.js" \
  | tr '\n' ' ' | grep -oE 'vec4 getIBLVolumeRefraction\([^)]+\)'
```

### 2. GLSL does not allow nested function definitions

```glsl
// Error! GLSL does not support defining functions within functions
void main() {
  float myRand(vec2 co) { return fract(sin(...)); } // Compilation failed
}

// Correct: function must be in global scope
float myRand(vec2 co) { return fract(sin(...)); }
void main() {
  float r = myRand(uv);
}
```

### 3. Conditional compilation macro protection

Some variables are only available under certain macros:
- `vWorldPosition` → requires `USE_TRANSMISSION` enabled
- `vTransmissionMapUv` → requires `USE_TRANSMISSIONMAP` enabled
- `roughnessFactor` → available after `lights_physical_fragment`

```glsl
// When replacing #include <transmission_fragment>
// The original code comes with #ifdef USE_TRANSMISSION, and the replacement code must also contain it
#ifdef USE_TRANSMISSION
  // ...your code
#endif
```

### 4. Variable name conflict

Injected global functions/variables may conflict with Three.js internals:
- Avoid using common names such as `hash`, `random`, `noise` etc.
- Prefix the custom function: `snoise` → OK, `random` → possible conflict
- Uniform names are prefixed with `u`: `uDistortion`, `uNoiseTime`

## Recommended mode

### Safe injection: modify normal without replacing the entire chunk

```javascript
material.onBeforeCompile = (shader) => {
  shader.uniforms.uDistortion = { value: 0 };
  shader.uniforms.uNoiseTime = { value: 0 };

  //Add uniform statement + utility function at the front of fragment shader
  shader.fragmentShader = `
    uniform float uDistortion;
    uniform float uNoiseTime;
    ${noiseGLSL}
  ` + shader.fragmentShader;

  //Insert normal perturbation before transmission_fragment
  shader.fragmentShader = shader.fragmentShader.replace(
    '#include <transmission_fragment>',
    `
    #ifdef USE_TRANSMISSION
    {
      //Perturbation normal affects the refraction direction
      if (uDistortion > 0.0) {
        normal = normalize(normal + uDistortion * vec3(
          snoiseFractal(vWorldPosition * 0.08 + vec3(uNoiseTime)),
          snoiseFractal(vWorldPosition.zxy * 0.08 - vec3(uNoiseTime)),
          snoiseFractal(vWorldPosition.yxz * 0.08)
        ));
      }
    }
    #endif
    #include <transmission_fragment>
    `
  );
};
```

### Complete replacement: when random multi-sampling + color difference is required

When you need the graininess (random sampling noise) and color difference effects of MeshTransmissionMaterial,
`#include <transmission_fragment>` must be replaced in its entirety. Key points:

1. Keep `#ifdef USE_TRANSMISSION` / `#endif` packages
2. Keep the `#ifdef` blocks of transmissionMap and thicknessMap
3. Use the correct version of the `getIBLVolumeRefraction` signature
4. When processing color difference by yourself, pass `dispersion = 0.0` and use different IOR to sample R/G/B
5. Low sample count (6) + random offset per pixel → produces visible film grain

## Quick visual effects source check

| Effect | Source | Implementation |
|------|------|----------|
| Glass refraction | MeshPhysicalMaterial `transmission` | Three.js built-in |
| chromatic aberration | different IOR sampling R/G/B | replacement transmission_fragment |
| Film grain | Low sample count + random direction per pixel | Replace transmission_fragment |
| Organic distortion | simplex noise perturbs normal/refraction direction | onBeforeCompile injection |
| Color offset | `dispersion` property (r167+) | MeshPhysicalMaterial built-in |