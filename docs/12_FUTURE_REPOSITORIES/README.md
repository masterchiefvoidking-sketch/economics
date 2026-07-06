# 12 — Future Repositories

## Purpose

Catalog planned child and sibling repositories that will extend the economics kingdom with specialized depth. This repository remains the **canonical parent** — defining architecture, boundaries, and vocabulary.

## Repository Catalog

### Core Domains

| Repository | Parent Domain | Description |
|------------|---------------|-------------|
| `microeconomics` | 02_MICROECONOMICS | Deep dive into consumer/producer theory, welfare, and market failure |
| `macroeconomics` | 03_MACROECONOMICS | Aggregate models, cycles, and national accounts |
| `market-theory` | 04_MARKETS | Formal market structure and design theory |
| `labor-economics` | 05_LABOR | Employment, wages, human capital, and search |
| `behavioral-economics` | 10_BEHAVIORAL_ECONOMICS | Biases, heuristics, and behavioral models |
| `game-theory` | 09_GAME_THEORY | Strategic interaction, equilibria, and mechanism games |
| `trade` | 06_TRADE | Comparative advantage, trade policy, and global chains |

### Modeling and Analysis

| Repository | Parent Domain | Description |
|------------|---------------|-------------|
| `economic-modeling` | 01_ECONOMICS_MODEL | Formal model specifications, notation, and validation |
| `economic-forecasting` | 11_FORECASTING | Forecast methods, scenarios, and evaluation |
| `economic-simulation` | 01, 11 | Agent-based and system dynamics simulations |
| `econometrics` | 11_FORECASTING | Statistical estimation, inference, and causal methods |
| `economic-history` | 00_OVERVIEW | Historical case studies and long-run patterns |
| `market-analysis` | 04_MARKETS | Analytical frameworks for market assessment |

### Applied Topics

| Repository | Parent Domain | Description |
|------------|---------------|-------------|
| `productivity` | 08_PRODUCTIVITY | Measurement, drivers, and growth accounting |
| `resource-allocation` | 08_PRODUCTIVITY | Optimal allocation across competing uses |
| `economic-policy` | 03_MACROECONOMICS | Policy design, evaluation, and trade-offs |
| `competition` | 04_MARKETS | Competitive dynamics, antitrust, and strategy |
| `supply-demand` | 02_MICROECONOMICS | Supply/demand mechanics and elasticity |
| `pricing-theory` | 04_MARKETS | Price formation, discrimination, and strategy |
| `inflation` | 03_MACROECONOMICS | Price dynamics, expectations, and measurement |
| `growth` | 03_MACROECONOMICS | Long-run growth theory and empirics |
| `development-economics` | 03, 06 | Low-income economies, institutions, and convergence |
| `public-economics` | 03_MACROECONOMICS | Taxation, public goods, and social insurance |
| `institutional-economics` | 07_INCENTIVES | Rules, norms, and organizational economics |

## Spawn Criteria

A future repository should be created when:

1. A domain has enough depth to warrant its own documentation and governance
2. Boundaries with sibling repos and other kingdoms are clear
3. The parent `economics` kingdom has defined the domain's place in the architecture
4. There is a concrete use case in the personal digital ecosystem

## Naming Convention

- Lowercase, hyphen-separated: `labor-economics`, `game-theory`
- Economics prefix where disambiguation is needed: `economic-modeling`, `economic-forecasting`
- No runtime or implementation implied by name alone

## Dependency Map

```
economics (this repo)
├── microeconomics
│   ├── supply-demand
│   └── pricing-theory
├── macroeconomics
│   ├── inflation
│   ├── growth
│   ├── economic-policy
│   ├── public-economics
│   └── development-economics
├── market-theory
│   ├── competition
│   └── market-analysis
├── labor-economics
├── trade
├── behavioral-economics
├── game-theory
├── productivity
│   └── resource-allocation
├── economic-modeling
│   ├── econometrics
│   └── economic-simulation
├── economic-forecasting
├── economic-history
└── institutional-economics
```

## Status

All repositories listed are **planned**. None exist yet unless noted otherwise in the roadmap.
