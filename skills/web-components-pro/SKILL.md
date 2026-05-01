---
name: web-components-pro
description: >
  Custom Elements, Shadow DOM, HTML templates, and framework-free UI components.
  Activate when building reusable web components without framework dependencies.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Web Components Pro

## When to Activate
- Building framework-agnostic reusable components
- Creating isolated UI components with Shadow DOM
- Publishing web components to npm
- Embedding widgets that work in any framework

## Core Patterns

- **Custom Elements**: Extend `HTMLElement`; define with `customElements.define('my-tag', MyClass)`
- **Shadow DOM**: `attachShadow({ mode: 'open' })` — encapsulates styles and DOM
- **Lifecycle hooks**: `connectedCallback`, `disconnectedCallback`, `attributeChangedCallback`, `adoptedCallback`
- **Observed attributes**: Static `observedAttributes` array + `attributeChangedCallback` for reactive props
- **HTML Templates**: `<template>` element cloned into Shadow DOM — efficient rendering
- **CSS custom properties**: The only CSS that crosses Shadow DOM boundary — use for theming
- **Parts**: `::part(button)` in consuming CSS styles elements with `part="button"` attribute
- **Slots**: Named and default slots allow content projection from light DOM into shadow
- **Lite-element/Lit**: Google's Lit library provides reactive properties, templates, and decorators
- **Form participation**: Use `ElementInternals` for form-associated custom elements

## Example Usage

```javascript
class SchoolButton extends HTMLElement {
  static observedAttributes = ['variant', 'disabled'];

  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }

  connectedCallback() {
    this.render();
  }

  attributeChangedCallback() {
    this.render();
  }

  render() {
    const variant = this.getAttribute('variant') || 'primary';
    this.shadowRoot.innerHTML = `
      <style>
        :host { display: inline-block; }
        button {
          padding: 0.5rem 1.5rem;
          border-radius: 0.5rem;
          border: none;
          cursor: pointer;
          background: var(--btn-bg, #6366f1);
          color: var(--btn-color, white);
        }
        :host([disabled]) button { opacity: 0.5; pointer-events: none; }
      </style>
      <button part="button">
        <slot></slot>
      </button>
    `;
  }
}

customElements.define('school-button', SchoolButton);
```

```html
<!-- Usage -->
<school-button variant="primary">Click me</school-button>

<!-- Theme via CSS custom properties -->
<style>
  school-button { --btn-bg: #ec4899; }
</style>
```

## Key Principles
1. Shadow DOM is optional — not every component needs full encapsulation
2. CSS custom properties are your theming API — document all supported variables
3. `mode: 'open'` for most components; `mode: 'closed'` only for security-sensitive widgets
4. Test in Safari — web components support has lagged historically
5. Use `ElementInternals` when building form inputs — enables native form participation
