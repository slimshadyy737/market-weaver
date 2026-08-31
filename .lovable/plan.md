# Aegis — Phase 1: Market Simulation & Smart Execution Prototype

## One important correction up front

This environment runs a TypeScript/React full-stack app (TanStack Start on an edge runtime). There is no Python runtime, so a Python/FastAPI backend cannot run here. Everything else in your spec is buildable exactly as described — the simulation engine, order books, slippage/fee models, smart router, benchmarking, backtester, risk engine, experiment mode, CSV export.

Plan: build the engine as a **pure, framework-free TypeScript core** (`src/aegis/**`) with the same module boundaries you specified, zero React/DOM imports, and typed interfaces. That core is a 1:1 port target — if you later want Python or C++, the module contracts (`MarketDataSource`, `ExecutionEngine`, `Router`, `Settlement`) translate directly. Nothing quantitative lives in the UI.

## Architecture

```text
src/aegis/
  config.ts             ExchangeConfig, RiskLimits, SimConfig (editable, no magic numbers)
  types.ts              Side, Order, Fill, ExecutionReport, RouteLeg, Level
  rng.ts                seeded PRNG (mulberry32) -> full reproducibility
  market/
    orderBook.ts        levels, bestBid/bestAsk, spread, depth(n), imbalance, walkBook()
    exchange.ts         Exchange: book + fee + latency + liquidity profile
    marketSimulator.ts  GBM price path, spread/liquidity drift, volatility spikes, tick()
    liquidity.ts        depth-at-bps, available qty within price band
  execution/
    slippage.ts         abs + pct slippage vs arrival best price
    fees.ts             maker/taker bps per exchange
    executionEngine.ts  ExecutionEngine interface + SimulatedExecutionEngine (walks book,
                        partial fills, latency, VWAP, total cost)
    smartRouter.ts      Router interface + DeterministicRouter (marginal-cost allocation)
  strategies/
    baseStrategy.ts     Strategy interface
    naive.ts  bestPrice.ts  smartExecution.ts
  analytics/
    metrics.ts  benchmarking.ts  pnl.ts
  backtesting/
    backtester.ts       N orders, per-strategy aggregates, per-order series
  agent/
    intentParser.ts     deterministic NL -> {action, asset, qty, objective, maxSlippageBps}
  risk/
    riskEngine.ts       max order, max position, max slippage, max exposure %, max loss
```

Data flow:

```text
seed -> MarketSimulator.tick() -> Exchange[] (order books)
     -> AgentIntent | ExecutionPanel -> Order
     -> RiskEngine.check() --reject--> reason
     -> Router.route(order, exchanges, objective) -> RouteLeg[]
     -> ExecutionEngine.execute(legs) -> Fill[] -> ExecutionReport
     -> Benchmark(naive, bestPrice, aegis) -> improvement %
```

Interfaces to make Phase 2+ drop-in: `MarketDataSource` (Simulated -> Live), `ExecutionEngine` (Simulated -> C++ bridge), `Router` (Deterministic -> ML), `SettlementProvider` (Simulated -> stablecoin).

## Smart router algorithm (deterministic, no ML)

Greedy marginal-cost allocation in small slices (e.g. 0.05 BTC or qty/200):
1. For each exchange, compute the *marginal* all-in cost of the next slice: next-level price from the live book + fee bps + latency penalty (objective-weighted) + slippage already accrued.
2. Assign the slice to the cheapest marginal cost venue that still has depth and is under its exposure cap.
3. Repeat until filled or liquidity exhausted (then report partial fill).
Objective switches the weight vector: `MIN_COST` (cost only), `MIN_SLIPPAGE` (penalize book walk depth), `MIN_LATENCY` (penalize venue latency). Every allocation step records a reason string so the UI can explain *why* each leg exists.

## Frontend (Bloomberg-terminal restraint)

Design system in `src/styles.css`: near-black canvas, tabular monospace numerals for all figures, amber/cyan accents, thin rules, no gradients, no glow. Data-dense tables, small type.

Routes:
- `/` — Terminal: market overview, exchange comparison table, live order books (Alpha/Beta/Gamma), execution panel (asset/side/size/objective), Aegis recommendation with route split + reasoning, execution results, benchmark bar chart. Start / pause / reset / speed controls driving the simulator loop.
- `/research` — Experiment mode: orders count, avg size, volatility, market condition, seed -> run backtest -> aggregates + charts (cost over time, slippage distribution, savings distribution, strategy comparison) + CSV export + experiment summary card.
- `/agent` — Agent Intent: free-text box -> parsed structured constraints -> risk check -> routed execution preview.
- `/docs` — Architecture, algorithm explanation, roadmap Phase 1-6, disclaimer.

Simulation runs client-side in a `useAegisSimulation` hook (interval-driven, cleanly cancellable). No server round-trip needed; the core is deterministic given a seed.

## Testing & docs

Vitest suites: order book (best bid/ask, spread, depth, imbalance), book walk (VWAP, partial fill), slippage, fees, router (beats naive cost, respects liquidity + exposure caps), risk engine rejections, benchmark savings math. Plus `README.md` with problem/solution, ASCII architecture diagram, features, setup, roadmap, and the educational-simulation disclaimer (also shown persistently in the UI footer).

## Build order

1. Core types, config, seeded RNG, order book + tests.
2. Exchanges + market simulator + liquidity.
3. Fees, slippage, execution engine + tests.
4. Smart router + strategies + benchmarking + tests.
5. Backtester + risk engine + tests.
6. Design system, terminal dashboard, live loop.
7. Research/experiment page + charts + CSV export.
8. Agent intent page, docs page, README.
