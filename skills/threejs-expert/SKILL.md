---
name: threejs-expert
description: >
  Three.js scenes, materials, lights, animations, and GLTF loaders.
  Activate when building 3D web experiences with Three.js.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Three.js Expert

## When to Activate
- Building 3D web scenes with Three.js
- Loading and animating GLTF/GLB models
- Implementing post-processing effects
- Creating interactive 3D product viewers

## Core Patterns

- **Scene setup**: Scene → Camera → Renderer → Lights → Objects — always in this order
- **PerspectiveCamera**: `fov: 60`, `aspect: width/height`, `near: 0.1`, `far: 1000` — standard setup
- **WebGLRenderer**: `antialias: true`, `alpha: true`; set `pixelRatio = Math.min(devicePixelRatio, 2)` — prevents pixelation
- **GLTFLoader**: Load `.glb` models; `scene.add(gltf.scene)`; `AnimationMixer` for embedded animations
- **Materials**: `MeshStandardMaterial` (PBR) for most; `MeshPhysicalMaterial` for glass/clearcoat; `ShaderMaterial` for custom
- **Lights**: DirectionalLight (sun) + AmbientLight (fill) + PointLight (accent) — common three-light setup
- **Orbit Controls**: `OrbitControls` for interactive camera; set `enableDamping: true` for smooth feel
- **Resize handling**: Update camera aspect and renderer size on window resize — prevent stretching
- **Dispose pattern**: `geometry.dispose(); material.dispose(); texture.dispose()` — prevent memory leaks
- **React Three Fiber**: `@react-three/fiber` — React reconciler for Three.js; cleaner code than imperative

## Example Usage

```typescript
// Basic Three.js scene
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls';

function createScene(canvas: HTMLCanvasElement) {
  const scene = new THREE.Scene();

  // Camera
  const camera = new THREE.PerspectiveCamera(60, canvas.clientWidth / canvas.clientHeight, 0.1, 1000);
  camera.position.set(0, 2, 5);

  // Renderer
  const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
  renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
  renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  renderer.toneMapping = THREE.ACESFilmicToneMapping;

  // Lights
  scene.add(new THREE.AmbientLight(0xffffff, 0.5));
  const sun = new THREE.DirectionalLight(0xffffff, 1.5);
  sun.position.set(5, 10, 5);
  scene.add(sun);

  // Controls
  const controls = new OrbitControls(camera, canvas);
  controls.enableDamping = true;
  controls.dampingFactor = 0.05;

  // Load GLTF model
  const loader = new GLTFLoader();
  loader.load('/models/product.glb', (gltf) => {
    scene.add(gltf.scene);
    // Center model
    const box = new THREE.Box3().setFromObject(gltf.scene);
    const center = box.getCenter(new THREE.Vector3());
    gltf.scene.position.sub(center);
  });

  // Animation loop
  function animate() {
    requestAnimationFrame(animate);
    controls.update();
    renderer.render(scene, camera);
  }
  animate();

  // Resize
  const observer = new ResizeObserver(() => {
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(canvas.clientWidth, canvas.clientHeight);
  });
  observer.observe(canvas);

  return { scene, renderer, observer };
}
```

## Key Principles
1. Always set `pixelRatio = Math.min(devicePixelRatio, 2)` — beyond 2 is imperceptible but costly
2. Dispose geometries, materials, textures when removing objects — Three.js doesn't garbage collect GPU resources
3. GLB (binary GLTF) is preferred over GLTF — single file, faster load, smaller size
4. Use React Three Fiber for complex scenes — imperative Three.js becomes unwieldy fast
5. Performance: merge static geometries; use instanced meshes for repeated objects; LOD for distance objects
