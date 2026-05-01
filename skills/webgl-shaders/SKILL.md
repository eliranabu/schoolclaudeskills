---
name: webgl-shaders
description: >
  GLSL vertex/fragment shaders, uniforms, varyings, and custom WebGL effects.
  Activate when writing custom WebGL shaders or GLSL programs.
origin: SchoolClaude
tools: Read, Write, Edit
---

# WebGL Shaders

## When to Activate
- Writing custom GLSL shaders
- Creating GPU-accelerated visual effects
- Building shader-based post-processing
- Learning or teaching WebGL fundamentals

## Core Patterns

- **Pipeline**: JavaScript creates buffers → vertex shader processes geometry → rasterization → fragment shader colors pixels
- **Vertex shader**: Transforms vertex positions (`gl_Position = projMatrix * viewMatrix * modelMatrix * vec4(pos, 1.0)`)
- **Fragment shader**: Outputs pixel color (`gl_FragColor = vec4(r, g, b, 1.0)`)
- **Uniforms**: JS → shader — `gl.uniform1f(loc, value)` — constant per draw call; time, resolution, mouse
- **Attributes**: Per-vertex data — position, normal, UV — passed via buffer
- **Varyings**: Vertex → fragment interpolated data — UV coords, colors, normals
- **Textures**: `sampler2D` uniform; `texture2D(sampler, uv)` in fragment shader
- **UV coordinates**: `0.0 to 1.0` covering the quad — use for noise, patterns, texture sampling
- **Math operations**: `mix()` = lerp; `clamp()`, `step()`, `smoothstep()` — the core shader math toolkit
- **GLSL ES 300**: `#version 300 es` — `in/out` instead of `attribute/varying`; required for WebGL2

## Example Usage

```glsl
// Vertex shader (WebGL2 / GLSL ES 300)
#version 300 es

in vec2 a_position;
in vec2 a_uv;

out vec2 v_uv;

void main() {
  v_uv = a_uv;
  gl_Position = vec4(a_position, 0.0, 1.0);
}
```

```glsl
// Fragment shader — animated wave effect
#version 300 es
precision mediump float;

in vec2 v_uv;
out vec4 fragColor;

uniform float u_time;
uniform vec2 u_resolution;

void main() {
  vec2 uv = v_uv;

  // Wave displacement
  float wave = sin(uv.x * 10.0 + u_time * 2.0) * 0.05;
  uv.y += wave;

  // Color based on UV
  vec3 color = mix(
    vec3(0.388, 0.400, 0.945),  // Purple (#6366f1)
    vec3(0.925, 0.282, 0.471),  // Pink (#ec4899)
    uv.x + sin(u_time) * 0.1
  );

  fragColor = vec4(color, 1.0);
}
```

```javascript
// JavaScript: compile + link + set uniform
function createShader(gl, type, source) {
  const shader = gl.createShader(type);
  gl.shaderSource(shader, source);
  gl.compileShader(shader);
  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    throw new Error(gl.getShaderInfoLog(shader));
  }
  return shader;
}

// Animation loop with time uniform
let startTime = Date.now();
function render() {
  const elapsed = (Date.now() - startTime) / 1000;
  gl.uniform1f(timeLoc, elapsed);
  gl.drawArrays(gl.TRIANGLES, 0, 6);
  requestAnimationFrame(render);
}
```

## Key Principles
1. GLSL is statically typed — all variables need explicit types; no implicit conversions
2. `mediump float` is sufficient for most effects; `highp` for calculations requiring precision
3. Branching in shaders is expensive on GPU — prefer `mix(a, b, step(threshold, value))` over `if`
4. Check `gl.getShaderInfoLog()` and `gl.getProgramInfoLog()` — errors are silent without them
5. `smoothstep(a, b, x)` is the most useful GLSL function — learn it deeply
