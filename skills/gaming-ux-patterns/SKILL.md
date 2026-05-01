---
name: gaming-ux-patterns
description: >
  HUDs, minimaps, resource bars, and battle UI design and audit patterns.
  Activate when designing or auditing game UI/UX components.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Gaming UX Patterns

## When to Activate
- Designing game HUD elements
- Auditing battle or in-game UI
- Building minimap or radar components
- Creating health/resource bar systems

## Core Patterns

- **HUD quadrants**: Bottom-left = player stats; Bottom-right = inventory/actions; Top-left = map; Top-center = objective
- **Diegetic vs non-diegetic**: Diegetic UI exists in the game world (health pack glows); non-diegetic is overlay (HP bar)
- **Readable at distance**: All HUD text minimum 24px; numbers use bold monospace; icons with outline not just flat
- **Color coding**: Health = green/red; mana/energy = blue; stamina = yellow; consistent across whole game
- **Safe zones**: Consoles have 5-10% overscan — never put critical info in outer 10% of screen
- **Minimap design**: Player always centered or at fixed position; enemies shown with danger colors; FOW = dark overlay
- **Damage indicators**: Directional red flash on screen edge showing hit direction; intensity = damage magnitude
- **Resource bar animation**: Smooth drain/fill, not snap; brief flash on critical threshold; color shift at 25%
- **Contextual UI**: Show relevant info for current situation; hide unneeded elements in safe zones
- **Accessibility**: Colorblind modes (protanopia/deuteranopia); UI scale slider; subtitles for all audio cues

## Example Usage

```css
/* Resource bar with smooth animation */
.resource-bar {
  position: relative;
  background: rgba(0,0,0,0.6);
  border-radius: 4px;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.2);
}
.resource-bar__fill {
  height: 100%;
  transition: width 0.3s ease;
  background: linear-gradient(90deg, #22c55e, #4ade80);
}
.resource-bar--critical .resource-bar__fill {
  background: linear-gradient(90deg, #dc2626, #ef4444);
  animation: pulse-critical 0.5s ease infinite alternate;
}
@keyframes pulse-critical { to { opacity: 0.7; } }

/* Directional damage indicator */
.damage-indicator {
  position: fixed;
  pointer-events: none;
}
.damage-indicator-top    { top: 0; left: 25%; right: 25%; height: 80px; }
.damage-indicator-bottom { bottom: 0; left: 25%; right: 25%; height: 80px; }
/* Background radial gradient red fade shows hit direction */
```

## Key Principles
1. HUD should recede when not needed — the game world is primary, UI is secondary
2. Every UI element needs a "no-HUD" equivalent for screenshot/accessibility mode
3. Test UI at minimum screen resolution AND TV-distance viewing (2-3 meters)
4. Colorblind accessibility is not optional — ~8% of male players have color blindness
5. Cognitive load: player can track 7±2 pieces of information simultaneously — never exceed this
