---
name: game-economy-design
description: >
  Game economy balance with currency, inflation control, sink/source, and multi-currency design.
  Activate when designing game economies, virtual currencies, or in-game marketplaces.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Game Economy Design

## When to Activate
- Designing virtual currency systems
- Balancing economy inflation/deflation
- Creating sink-and-source models
- Designing premium vs earnable currency split

## Core Patterns

- **Dual currency**: Soft currency (earn by playing) + Hard currency (purchased) — different scarcity and use cases
- **Source vs Sink**: Every currency needs balanced inflows (sources) and destruction mechanisms (sinks)
- **Inflation control**: Sinks must consume at least 80% of sources or economy inflates over time
- **Hard currency premium**: Reserve for cosmetics and convenience — never for power (pay-to-win drives churn)
- **Daily budget**: Design for sustainable daily earning — enough to feel rewarding, not so much it trivializes
- **Price anchoring**: Offer 3-4 pack sizes; middle option should be the intended purchase (decoy effect)
- **First purchase hook**: Starter pack (80% discount, one-time) — first purchase converts to second 3× rate
- **Booster economics**: Time-limited multipliers increase spending rate without inflating permanent balance
- **Player segmentation**: Dolphins (mid spenders) generate 60% of revenue — optimize for them, not whales
- **Simulation**: Model economy with spreadsheet before launch — project 30/60/90 day balance per player type

## Example Usage

```
Economy model for a mobile RPG:

SOURCES (daily, average player):
  - Daily quest reward:    200 gold
  - Battle completion:     50-150 gold  
  - Achievement bonus:     30 gold/day avg
  Total daily source:      ~350 gold

SINKS:
  - Stamina refill:        100 gold (optional but common)
  - Gear enhancement:      80-200 gold (required for progression)
  - Cosmetic market:       50-500 gold (optional)
  Minimum daily sink:      ~180 gold (51% rate)

BALANCE CHECK: 
  Sink/Source ratio = 180/350 = 51% — need more sinks or reduce sources
  Target: 80%+ sink rate to prevent inflation
  
RECOMMENDATION: Add a 150g daily gacha pull (earnable, not premium)
  New ratio: 330/350 = 94% — balanced
```

## Key Principles
1. Economy inflation is irreversible at scale — design sinks before launch, not after
2. Separate economies for PvE and PvP — player-to-player trading causes hyperinflation
3. Never reduce existing rewards — only add new sinks; reducing sources causes massive backlash
4. Daily login bonuses create habit but don't substitute for core loop engagement
5. Log all economic transactions for every player — economic exploits appear in the data first
