# 01 — Economics Model

## Purpose

Define the core abstractions and frameworks that unify all economic domains in this kingdom.

## Core Abstractions

### Agents

Economic actors — individuals, firms, governments (as modeled entities), and institutions — that make decisions under constraints.

### Resources

Inputs to production: labor, capital, land, knowledge, and time. All are scarce.

### Preferences

Rankings over outcomes. Agents act to improve their position according to preferences, subject to constraints.

### Constraints

Budgets, time, regulation, technology, and institutional rules that limit feasible choices.

### Production Functions

Mappings from inputs to outputs. Capture how value is created through transformation of resources.

### Utility and Welfare

Measures of satisfaction or well-being. Used to evaluate outcomes and compare alternatives.

### Equilibrium

A state where no agent has incentive to unilaterally deviate, given others' behavior.

### Externalities

Effects of one agent's actions on others not reflected in market prices.

## Framework Layers

```
┌─────────────────────────────────────────┐
│  11_FORECASTING — prediction & scenarios │
├─────────────────────────────────────────┤
│  09_GAME_THEORY — strategic interaction  │
│  10_BEHAVIORAL — bounded rationality     │
├─────────────────────────────────────────┤
│  02_MICRO — agents & firms               │
│  03_MACRO — aggregates & cycles          │
├─────────────────────────────────────────┤
│  04_MARKETS  05_LABOR  06_TRADE          │
│  07_INCENTIVES  08_PRODUCTIVITY          │
├─────────────────────────────────────────┤
│  01_ECONOMICS_MODEL — core abstractions  │
└─────────────────────────────────────────┘
```

## Modeling Principles

1. **State what is assumed** — Every model rests on explicit assumptions.
2. **Separate positive from normative** — Describe what is vs. what ought to be.
3. **Identify margins** — Decisions happen at the margin; analyze incremental changes.
4. **Track stocks and flows** — Capital, debt, inventory, and knowledge accumulate over time.
5. **Model feedback loops** — Output affects income; income affects demand; demand affects output.
6. **Acknowledge uncertainty** — Point forecasts are insufficient; distributions and scenarios matter.

## Relationship to Future Repositories

| Future Repository | Model Role |
|-------------------|------------|
| `economic-modeling` | Formal model specifications and notation |
| `economic-simulation` | Agent-based and system dynamics implementations |
| `econometrics` | Statistical estimation and inference |
| `supply-demand` | Core micro market mechanics |

## Status

Framework defined. No formal notation or implementation in this repository.
