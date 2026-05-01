---
name: i18n-l10n-pro
description: >
  react-i18next, locale handling, pluralization, and date/number formatting.
  Activate when adding internationalization or multi-language support.
origin: SchoolClaude
tools: Read, Write, Edit, Grep
---

# i18n / l10n Pro

## When to Activate
- Adding multi-language support to a React app
- Setting up locale-aware date/number formatting
- Handling pluralization rules
- RTL/LTR language switching

## Core Patterns

- **react-i18next**: `useTranslation` hook; `Trans` component for JSX in translations; `i18next-http-backend` for lazy loading
- **Locale detection**: Browser language → stored preference → URL prefix → fallback to `en`
- **Namespace splitting**: `common`, `auth`, `dashboard` namespaces — lazy load only needed translations
- **Pluralization**: ICU message format handles complex rules — `{count, plural, one {# item} other {# items}}`
- **Interpolation**: `t('greeting', { name: 'David' })` → `"Hello, David"` — never string-concatenate
- **Date formatting**: `Intl.DateTimeFormat(locale, { dateStyle: 'medium' })` — locale-aware, no library needed
- **Number formatting**: `Intl.NumberFormat(locale, { style: 'currency', currency: 'ILS' })` for ₪
- **Translation extraction**: `i18next-scanner` finds all `t()` calls and generates keys — prevents missed strings
- **Fallback strategy**: Missing key → fallback language → key itself — never show raw key to users
- **Right-to-left**: Apply `dir="rtl"` on `<html>` when locale is Hebrew/Arabic; CSS logical properties

## Example Usage

```typescript
// i18next setup
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import Backend from 'i18next-http-backend';
import LanguageDetector from 'i18next-browser-languagedetector';

i18n
  .use(Backend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    supportedLngs: ['en', 'he', 'ar'],
    defaultNS: 'common',
    ns: ['common', 'auth', 'dashboard'],
    backend: { loadPath: '/locales/{{lng}}/{{ns}}.json' },
    detection: {
      order: ['querystring', 'localStorage', 'navigator'],
      lookupQuerystring: 'lang',
      caches: ['localStorage']
    }
  });
```

```json
// locales/he/common.json
{
  "greeting": "שלום, {{name}}!",
  "items_count": "{{count}} פריטים",
  "items_count_one": "פריט אחד",
  "btn_submit": "שלח",
  "nav_home": "בית"
}
```

```tsx
// Usage
function Greeting({ name }: { name: string }) {
  const { t, i18n } = useTranslation('common');

  return (
    <div dir={i18n.dir()}>
      <h1>{t('greeting', { name })}</h1>
      <p>{t('items_count', { count: 5 })}</p>

      {/* Complex JSX in translation */}
      <Trans i18nKey="privacy_notice">
        By continuing you agree to our <a href="/privacy">privacy policy</a>
      </Trans>
    </div>
  );
}
```

## Key Principles
1. Never hardcode strings in JSX — every user-visible string must be in a translation file
2. Translation keys are code — use descriptive keys (`submit_button`) not indexes (`btn_1`)
3. Test pluralization rules — English has 2 forms; Arabic has 6; Hebrew has its own rules
4. Dir and text-align must both be set for proper RTL — `dir="rtl"` alone is not enough
5. Lazy-load translations by namespace — don't ship the entire translation file upfront
