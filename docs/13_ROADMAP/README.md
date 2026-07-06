# 13 — Roadmap

## Purpose

Phased plan for evolving the economics kingdom from foundation documentation to a fully connected ecosystem of specialized repositories.

---

## Phase 0 — Kingdom Foundation (Current)

**Goal:** Establish canonical architecture, boundaries, and vocabulary.

| Deliverable | Status |
|-------------|--------|
| README with mission and principles | Done |
| Domain documentation (00–11) | Done |
| Future repository catalog | Done |
| Baseline audit (`docs/repair/BASELINE_RESULT.md`) | Done |
| Roadmap (this document) | Done |

**Exit criteria:** All domain folders contain README definitions. No runtime code. Boundaries with commerce, finance, marketing, and government are explicit.

---

## Phase 1 — Core Domain Repositories

**Goal:** Spawn the highest-leverage child repositories.

| Priority | Repository | Rationale |
|----------|------------|-----------|
| 1 | `microeconomics` | Foundation for all market-level reasoning |
| 2 | `macroeconomics` | Foundation for aggregate and policy reasoning |
| 3 | `economic-modeling` | Shared notation and model standards |
| 4 | `market-theory` | Unifies market structure vocabulary |
| 5 | `labor-economics` | Critical for productivity and growth |

**Exit criteria:** Each repo has its own README, domain docs, and explicit parent reference to `economics`.

---

## Phase 2 — Applied and Analytical Repositories

**Goal:** Add depth in forecasting, trade, behavior, and competition.

| Repository | Depends On |
|------------|------------|
| `economic-forecasting` | macroeconomics, economic-modeling |
| `trade` | microeconomics, macroeconomics |
| `behavioral-economics` | microeconomics |
| `game-theory` | microeconomics |
| `competition` | market-theory |
| `productivity` | labor-economics, macroeconomics |

---

## Phase 3 — Specialized Topics

**Goal:** Cover remaining catalog entries.

- `supply-demand`, `pricing-theory`, `inflation`, `growth`
- `development-economics`, `public-economics`, `institutional-economics`
- `resource-allocation`, `market-analysis`, `economic-history`
- `econometrics`, `economic-simulation`

---

## Phase 4 — Ecosystem Integration

**Goal:** Define cross-kingdom interfaces without owning adjacent domains.

| Integration | Partner Kingdom | Interface |
|-------------|-----------------|-----------|
| Price theory → execution | commerce | Pricing guidelines, not checkout |
| Capital allocation theory | finance | Allocation frameworks, not portfolios |
| Demand theory | marketing | Elasticity concepts, not campaigns |
| Policy economics | government | Analysis frameworks, not legislation |
| Agent models | AI | Behavioral specs, not model weights |

---

## Non-Goals (Permanent)

These will never be in scope for the economics kingdom:

- Trading engines or market simulators
- Financial model implementations
- Provider integrations (data vendors, exchanges)
- Runtime services or APIs
- Commerce checkout or payment flows

---

## Review Cadence

- **After each phase:** Update `docs/repair/BASELINE_RESULT.md`
- **When spawning a child repo:** Update `docs/12_FUTURE_REPOSITORIES/` status
- **On kingdom boundary disputes:** Update `docs/00_OVERVIEW/` boundaries table
