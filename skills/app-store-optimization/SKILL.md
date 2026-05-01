---
name: app-store-optimization
description: >
  ASO metadata, screenshots, keywords, and ratings strategy.
  Activate when optimizing app store listings or improving app discoverability.
origin: SchoolClaude
tools: Read, Write, Edit
---

# App Store Optimization

## When to Activate
- Optimizing App Store or Google Play listing
- Writing app metadata and keyword strategy
- Designing app store screenshots
- Building review request strategy

## Core Patterns

- **Title field**: App name (30 char max iOS) — highest weighted ASO field; primary keyword in name
- **Subtitle (iOS)**: 30 chars; secondary keyword; value proposition — "Learn Hebrew with AI Tutor"
- **Keyword field (iOS)**: 100 chars, comma-separated; no spaces after comma; no repeated words from title/subtitle
- **Short description (Android)**: 80 chars; hooks in first 5 words — appears in search results
- **Long description**: First 3 lines visible before "more" — put key value prop first; include keywords naturally
- **Screenshots**: First 2-3 screenshots are most viewed; show core value immediately; captions over UI screenshots
- **Preview video**: Autoplay muted loop in store; show engaging 15-30sec of actual gameplay/usage
- **Ratings strategy**: Request review at positive moments (after success, not after errors); use `SKStoreReviewAPI`
- **Localization**: 5 languages doubles potential audience; metadata localization > binary localization for ASO
- **A/B testing**: App Store Connect (iOS) and Google Play Store Listing Experiments — test screenshots, icons

## Example Usage

```
iOS App Store Listing Optimization:

TITLE (30 chars max):
"SchoolClaude: Hebrew AI Tutor"
             ↑keyword      ↑keyword

SUBTITLE (30 chars max):
"Learn & Speak Hebrew Fast"
  ↑action ↑keyword  ↑benefit

KEYWORD FIELD (100 chars):
"hebrew,learn,teach,study,practice,tutor,ai,language,speaking,vocabulary,grammar,beginner,ulpan"
 ↑no spaces after commas ↑no duplication with title/subtitle

SCREENSHOTS SEQUENCE:
1. "Learn Hebrew in 5 minutes/day" (hook screenshot)
2. Core AI chat feature screenshot
3. Progress tracking/gamification screenshot
4. Specific feature screenshot (offline mode, etc.)
5. Social proof / community screenshot

REVIEW REQUEST TIMING:
- After completing first lesson (success moment)
- After reaching 7-day streak (habit moment)
- After user shares content (advocacy moment)
- NOT after error, NOT on launch, NOT repeatedly
```

## Key Principles
1. ASO is ongoing — review keyword rankings monthly and adjust
2. Screenshots are marketing material — design them for people scrolling, not users
3. Never buy or incentivize fake reviews — it violates store policy and damages ranking
4. Respond to all negative reviews — public responses show professionalism and affect conversion
5. Screenshots A/B test results can surprise you — never assume your first design is best
