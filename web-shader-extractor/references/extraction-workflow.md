# Shader code extraction: Agent Prompt and anti-obfuscation

## Agent deep extraction Prompt template

Start Agent (subagent_type: general-purpose) to analyze bundle:

```
Analyze the file /tmp/main.js (~X MB of minified JS bundle) and extract all VFX-related code.

What needs to be extracted:

1. **GLSL Shader source code**: Search for "precision", "uniform", "void main",
   Strings for "gl_FragColor", "gl_Position". Extract the complete vertex/fragment shader.

2. **Rendering related JS classes**: canvas/renderer creation, particle/geometry management,
   requestAnimationFrame animation loop, mouse interaction code.

3. **Symbol mapping table**: minified variable name → original meaning
   (THREE.Vector2, THREE.Color, THREE.Scene, etc.)

4. **Configuration and Parameters**: Default color, size, density and other adjustable parameters

Save all extracted code to /tmp/extracted-effects.txt and label it segmented by function.
```

**Key**: The Agent can see the complete file, and the main context cannot fit the 1MB+ bundle.

## Identify Minified symbols

Inferred from construction parameters and method calls:

```javascript
new ??(40, w/h, 0.1, 1000) → PerspectiveCamera(fov, aspect, near, far)
new ??(-1, 1, 1, -1, 0, 1) → OrthographicCamera
new ??({canvas, antialias, ...}) → WebGLRenderer
new ??(2, 2) → PlaneGeometry(w, h)
new ??(data, w, h, fmt, type) → DataTexture
new ??(w, h, {minFilter, ...}) → WebGLRenderTarget

??.setRenderTarget() → renderer
??.getElapsedTime() → clock
??.setAttribute() → bufferGeometry
```

## Framework unpacking (React / Vue, etc. → Vanilla JS)

Canvas effects are often wrapped by frameworks such as React/Vue. Shelling ideas:

1. **Find the entrance to side effects**: The Canvas initialization code in `useEffect`/`onMounted` is the core logic
2. **Collect cleanup**: All destruction operations (`removeEventListener`, `cancelAnimationFrame`, `observer.disconnect()`) are summarized into `destroy()` function
3. **Discard responsive packaging**: Canvas state (particle position, frame count, etc.) is only read and written in RAF, directly using `let` variables, without the need for `useState`/`ref` and other responsive containers.

Native APIs (`IntersectionObserver`, `ResizeObserver`, `matchMedia`, etc.) are not affected by the framework and remain unchanged.

## Anti-obfuscation rules

1. **Class name**: Inferred based on construction parameters and method calls
2. **Variable name**: Name according to purpose (`ringPos`, `particleScale`, `simMaterial`)
3. **Shader variables**: uniform/varying names are usually not minified (`uTime`, `vPosition`)
4. **Keep original GLSL**: shader code is usually a complete string, extracted directly
5. **String injection**: `${someVar.noise}` means that the noise library is injected into the shader