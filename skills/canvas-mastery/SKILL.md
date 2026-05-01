---
name: canvas-mastery
description: >
  2D canvas, pixel manipulation, compositing, and offscreen canvas.
  Activate when building canvas-based graphics, games, or image processing.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Canvas Mastery

## When to Activate
- Building canvas-based games or visualizations
- Image processing and pixel manipulation
- High-performance 2D rendering
- Offscreen canvas for worker threads

## Core Patterns

- **Context setup**: `canvas.getContext('2d', { alpha: false })` — disable alpha for opaque backgrounds (faster)
- **DPR scaling**: Multiply canvas size by `devicePixelRatio`; scale back with CSS — crisp on retina
- **Clear rect**: `ctx.clearRect(0, 0, w, h)` each frame for animated content; skip for static
- **Save/restore**: `ctx.save()` before transform; `ctx.restore()` after — never leave transforms hanging
- **Compositing**: `ctx.globalCompositeOperation = 'multiply'` for blending layers
- **Path performance**: `beginPath()` before each new path; without it, all paths redraw on stroke
- **ImageData**: `ctx.getImageData()/putImageData()` for pixel access — expensive; minimize calls
- **Offscreen canvas**: `new OffscreenCanvas(w, h)` in Web Worker — heavy rendering without blocking UI
- **Pattern fill**: `ctx.createPattern(img, 'repeat')` for tiled textures
- **Clip path**: `ctx.clip()` to constrain drawing to specific shape — masks

## Example Usage

```typescript
// Retina-crisp canvas setup
function setupCanvas(canvas: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1;
  const rect = canvas.getBoundingClientRect();

  canvas.width = rect.width * dpr;
  canvas.height = rect.height * dpr;
  canvas.style.width = rect.width + 'px';
  canvas.style.height = rect.height + 'px';

  const ctx = canvas.getContext('2d')!;
  ctx.scale(dpr, dpr);
  return { ctx, width: rect.width, height: rect.height };
}

// Efficient path-based drawing
function drawChart(ctx: CanvasRenderingContext2D, data: number[]) {
  const step = ctx.canvas.width / data.length;

  ctx.beginPath(); // Always start new path
  ctx.moveTo(0, data[0]);

  for (let i = 1; i < data.length; i++) {
    ctx.lineTo(i * step, data[i]);
  }

  ctx.strokeStyle = '#6366f1';
  ctx.lineWidth = 2;
  ctx.stroke();
}

// Pixel manipulation — grayscale filter
function applyGrayscale(canvas: HTMLCanvasElement) {
  const ctx = canvas.getContext('2d')!;
  const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
  const data = imageData.data;

  for (let i = 0; i < data.length; i += 4) {
    const avg = (data[i] + data[i+1] + data[i+2]) / 3;
    data[i] = data[i+1] = data[i+2] = avg;
  }

  ctx.putImageData(imageData, 0, 0);
}

// Offscreen canvas in Worker
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreen }, [offscreen]);
```

## Key Principles
1. `devicePixelRatio` scaling is required for crisp rendering on retina displays
2. Always `beginPath()` before drawing — without it, all previous paths redraw on every `stroke()`
3. Batch ImageData operations — `getImageData/putImageData` are slow; minimize calls
4. Offscreen canvas for animations involving heavy computation — keeps main thread smooth
5. `ctx.save()/restore()` are cheap — use liberally around state changes (transforms, styles)
