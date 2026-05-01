---
name: accessibility-pro
description: >
  WCAG 2.2, ARIA patterns, keyboard navigation, and screen reader support.
  Activate when auditing or building accessible web interfaces.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# Accessibility Pro

## When to Activate
- Auditing pages for WCAG 2.2 compliance
- Building accessible forms, modals, menus
- Fixing keyboard navigation issues
- Adding screen reader support

## Core Patterns

- **Color contrast**: AA requires 4.5:1 for normal text, 3:1 for large text; AAA is 7:1 — use `color-contrast()` CSS function
- **Focus management**: Move focus to modal when opened; return focus on close — never lose focus context
- **ARIA roles**: `role="dialog"` + `aria-modal="true"` + `aria-labelledby` for modals
- **Skip navigation**: First focusable element is "Skip to main content" link — required for keyboard users
- **Live regions**: `aria-live="polite"` for dynamic updates; `aria-live="assertive"` for errors only
- **Form labels**: Every input has a visible `<label>` OR `aria-label` — placeholder is NOT a label
- **Error messages**: `aria-describedby` linking input to error text; error identified in text not just color
- **Keyboard patterns**: Tab = next; Shift+Tab = previous; Arrow keys within composite widget; Escape = close/cancel
- **Image alt text**: Decorative images `alt=""`; informative images describe content; complex images need long description
- **Touch targets**: 44×44px minimum — WCAG 2.5.5 Success Criterion

## Example Usage

```html
<!-- Accessible modal -->
<dialog
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-title"
  aria-describedby="modal-desc"
>
  <h2 id="modal-title">Confirm Action</h2>
  <p id="modal-desc">This action cannot be undone.</p>
  <button autofocus>Cancel</button>
  <button>Confirm</button>
</dialog>

<!-- Accessible form field -->
<div class="field">
  <label for="email">Email address</label>
  <input
    id="email"
    type="email"
    aria-describedby="email-error"
    aria-invalid="true"
  />
  <span id="email-error" role="alert">
    Enter a valid email address
  </span>
</div>
```

```javascript
// Focus trap for modal
function trapFocus(element) {
  const focusable = element.querySelectorAll(
    'a, button, input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  element.addEventListener('keydown', (e) => {
    if (e.key !== 'Tab') return;
    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault(); last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault(); first.focus();
    }
  });
}
```

## Key Principles
1. Accessibility is not optional — it's a legal requirement in most jurisdictions
2. Test with actual screen readers (NVDA, JAWS, VoiceOver) not just automated tools
3. Keyboard-first design usually improves UX for all users, not just keyboard users
4. Automated tools catch ~30% of issues — manual testing is required
5. WCAG 2.2 AA is the target for most products; AAA for government/healthcare
