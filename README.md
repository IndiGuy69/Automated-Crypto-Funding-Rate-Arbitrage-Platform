# Automated Crypto Funding Rate Arbitrage Platform

> **Production-grade market-neutral funding arbitrage system built for Bybit using the official V5 API.**

---

# Case Study

## Executive Summary

This project involved designing and developing a fully automated funding rate arbitrage platform for the Bybit cryptocurrency exchange.

Unlike traditional algorithmic trading systems that attempt to predict market direction, this platform was built around a completely different objective—capturing recurring funding payments while maintaining a delta-neutral portfolio.

The client wanted software capable of continuously scanning the exchange, identifying profitable funding opportunities, executing hedged positions, monitoring those positions in real time, and exiting automatically once the statistical edge disappeared.

The final result was a production-oriented trading platform capable of operating continuously with minimal supervision while emphasizing reliability, risk management, and execution correctness.

---

# About the Client

The client was already familiar with funding rate arbitrage and had been executing trades manually.

The strategy itself was profitable, but the execution process presented several challenges.

Every few minutes the client had to:

* Monitor funding rates across hundreds of perpetual contracts
* Compare funding opportunities
* Verify spot market availability
* Check liquidity
* Calculate spreads
* Estimate borrow costs
* Determine whether the trade was still profitable
* Size positions manually
* Execute both hedge legs
* Continue monitoring until exit

The client wanted to automate this entire workflow.

---

# Business Problem

Although funding arbitrage is considered one of the safest crypto trading strategies, successful execution is far more difficult than it initially appears.

Most retail bots simply trade the highest funding rate.

Unfortunately, that approach ignores several critical variables:

* Liquidity
* Bid/Ask spread
* Spot vs Perpetual basis
* Borrow availability
* Borrow interest
* Margin requirements
* Order precision
* Exchange restrictions
* Partial execution risk
* API failures

Ignoring even one of these variables can eliminate the expected profit.

The objective of this project was to build a system that evaluates **actual trade quality**, not simply funding rate.

---

# Project Goals

The client requested a platform capable of:

* Scanning every USDT perpetual contract on Bybit
* Matching every perpetual with its spot market
* Supporting both positive and negative funding strategies
* Automatically calculating expected profitability
* Executing delta-neutral hedge positions
* Monitoring positions continuously
* Exiting automatically once profitability deteriorates
* Recovering safely after application restarts
* Operating unattended for long periods

The system also needed to be modular, configurable, and easy to maintain.

---

# Understanding Funding Rate Arbitrage

Funding arbitrage differs from speculative trading.

Instead of attempting to predict whether Bitcoin or Ethereum will rise or fall, the strategy attempts to capture periodic funding payments exchanged between long and short perpetual positions.

The objective is simple:

Remain market neutral while collecting funding payments.

---

## Positive Funding Strategy

When funding becomes sufficiently positive:

```
Buy Spot
Short Perpetual
```

Long traders pay funding.

Short traders receive funding.

The spot position offsets the directional exposure created by the perpetual short.

No borrowing is required.

---

## Negative Funding Strategy

When funding becomes sufficiently negative:

```
Borrow Asset
Sell Spot
Long Perpetual
```

Short traders pay funding.

Long traders receive funding.

However, this strategy introduces borrowing costs.

The platform therefore calculates:

```
Net Edge = Funding Income − Borrow Cost
```

Negative funding trades are only executed when the expected funding payment remains profitable after financing costs are deducted.

---

# Why This Project Was Challenging

On paper, funding arbitrage looks straightforward.

In production, it becomes a distributed systems problem.

A profitable opportunity depends on dozens of independent variables changing simultaneously.

The platform must answer questions such as:

* Is there enough liquidity?
* Is the spread acceptable?
* Is the basis already too large?
* Is borrowing available?
* Has borrowing become too expensive?
* Can both hedge legs be executed?
* Can the account support the required margin?
* Has funding already started changing?

The engineering challenge was transforming these constantly changing variables into deterministic trading decisions.

---

# System Architecture

The application follows a modular architecture.

Each component owns one responsibility.

```
                    +----------------------+
                    |    Configuration     |
                    +----------+-----------+
                               |
                               |
                    +----------v-----------+
                    |   Exchange Client    |
                    +----------+-----------+
                               |
          +--------------------+--------------------+
          |                                         |
          |                                         |
+---------v---------+                     +---------v---------+
| Market Scanner    |                     | Instrument Cache  |
+---------+---------+                     +---------+---------+
          |                                         |
          +--------------------+--------------------+
                               |
                    +----------v-----------+
                    | Opportunity Ranking  |
                    +----------+-----------+
                               |
                    +----------v-----------+
                    | Risk Manager         |
                    +----------+-----------+
                               |
                    +----------v-----------+
                    | Position Manager     |
                    +----------+-----------+
                               |
                    +----------v-----------+
                    | State Persistence    |
                    +----------------------+
```

This separation allows each component to evolve independently without affecting the rest of the system.

---

# Exchange Communication Layer

The platform communicates exclusively through the official Bybit V5 API.

Rather than calling exchange endpoints directly throughout the codebase, every request passes through a dedicated API abstraction layer.

Responsibilities include:

* Authentication
* Request validation
* Automatic retries
* Rate limit handling
* Error normalization
* Structured logging
* Exception handling

This keeps business logic completely independent from exchange-specific implementation details.

---

# Configuration Management

Every trading parameter is externally configurable.

Examples include:

* Trading capital
* Maximum capital utilization
* Funding thresholds
* Borrow thresholds
* Spread limits
* Liquidity filters
* Leverage
* Monitoring intervals
* Scan frequency
* Symbol blacklist

No source code changes are required to adjust runtime behavior.

Configuration validation occurs during application startup to prevent unsafe deployments.

---

# Market Discovery Engine

Instead of relying on a predefined watchlist, the platform scans every supported USDT perpetual contract.

Each scan retrieves:

* Current funding rate
* Spot market availability
* Spot price
* Perpetual mark price
* Bid price
* Ask price
* 24-hour turnover
* Instrument specifications

Markets without corresponding spot pairs are immediately discarded.

---

# Multi-Stage Opportunity Filtering

Every candidate passes through several validation stages.

## Stage 1 — Liquidity

Both spot and perpetual markets must satisfy minimum turnover requirements.

Illiquid markets are rejected immediately.

---

## Stage 2 — Spread

Bid/Ask spreads are calculated independently for both markets.

Large spreads increase execution cost.

Markets exceeding configured limits are ignored.

---

## Stage 3 — Basis

The difference between spot price and perpetual mark price is continuously monitored.

Large basis divergence increases execution risk.

Markets with excessive basis are rejected.

---

## Stage 4 — Borrow Analysis

Negative funding opportunities require additional evaluation.

The platform queries:

* Borrow availability
* Maximum borrowable quantity
* Hourly borrow interest

Borrowing costs are projected across the funding interval.

Actual profitability—not funding rate—is used for decision making.

---

# Opportunity Ranking

Instead of sorting by funding rate, candidates are ranked according to expected profitability.

Ranking considers:

* Net funding edge
* Borrow costs
* Bid/Ask spread
* Liquidity quality
* Execution cost

This produces a statistically stronger candidate selection process.

---

# Delta-Neutral Position Sizing

One of the most important engineering decisions involved maintaining true delta neutrality.

Rather than allocating equal dollar amounts independently, the system calculates one common asset quantity.

The workflow is:

1. Determine available account equity.
2. Apply capital utilization rules.
3. Split allocation between both legs.
4. Compute base asset quantity.
5. Round quantity to exchange precision.
6. Validate minimum order size.
7. Verify perpetual margin.
8. Reduce quantity if necessary.

The exact same asset quantity is traded on both spot and perpetual markets.

This minimizes directional market exposure.

---

# Trade Execution

Executing arbitrage safely requires more than placing two orders.

Positive funding execution:

```
Configure Leverage
↓
Buy Spot
↓
Short Perpetual
```

Negative funding execution:

```
Configure Leverage
↓
Long Perpetual
↓
Borrow + Sell Spot
```

Every stage must succeed before proceeding.

---

# Failure Recovery

Partial execution is one of the largest risks in automated arbitrage.

Example:

```
Spot Buy      ✔ Success
Perpetual Sell ✘ Failed
```

Without recovery logic:

The account now owns an unhedged spot position.

To eliminate this risk, the platform immediately attempts to unwind successful legs whenever subsequent execution fails.

Equivalent recovery procedures exist during position closing.

---

# Continuous Position Monitoring

Opening trades represents only a small portion of the platform.

Once positions exist, they remain under continuous evaluation.

The monitoring engine watches for:

* Funding deterioration
* Funding reversal
* Liquidity degradation
* Borrow cost increases
* Basis expansion
* Spread widening
* Profitability decay

Positions remain open only while the original statistical edge continues to exist.

---

# Reliability Engineering

Crypto exchange APIs are imperfect.

Temporary failures are expected.

The platform includes:

* Automatic retries
* Exponential backoff
* Exception classification
* Structured logging
* API error normalization

Transient failures recover automatically without interrupting trading.

---

# Crash Recovery

Unexpected restarts should never leave positions unmanaged.

Every active position is persisted using atomic JSON writes.

If the application restarts:

* Open positions are recovered.
* Monitoring resumes automatically.
* Duplicate trades are prevented.
* Existing hedges remain fully managed.

This significantly improves operational reliability.

---

# Operational Safety

Before allowing production deployment, several additional safety mechanisms were implemented.

* Dry-run simulation mode
* Testnet support
* Runtime configuration validation
* Maximum leverage limits
* Capital utilization limits
* Maximum concurrent positions
* Symbol blacklist

These features allow complete validation before risking live capital.

---

# Technology Stack

| Category        | Technology                     |
| --------------- | ------------------------------ |
| Language        | Python                         |
| Exchange API    | Official Bybit V5 API          |
| SDK             | PyBit                          |
| Retry Framework | Tenacity                       |
| Configuration   | Python Dotenv                  |
| Logging         | Structured Logging             |
| Persistence     | JSON State Storage             |
| Architecture    | Modular Object-Oriented Design |

---

# Results

The completed platform delivers a fully automated funding rate arbitrage solution capable of:

* Discovering opportunities across the entire exchange
* Evaluating real profitability instead of raw funding
* Maintaining delta-neutral exposure
* Managing execution safely
* Recovering automatically after failures
* Monitoring positions continuously
* Exiting intelligently when profitability deteriorates

Rather than functioning as a simple trading bot, the project evolved into a complete execution platform focused on correctness, robustness, and disciplined risk management.

---

# Key Engineering Highlights

✔ Complete market scanning engine

✔ Positive and negative funding support

✔ Dynamic borrow cost analysis

✔ Delta-neutral position sizing

✔ Automated opportunity ranking

✔ Multi-stage market validation

✔ Intelligent risk management

✔ Crash-safe state persistence

✔ API retry and recovery logic

✔ Production-ready modular architecture

---

# Conclusion

This project demonstrates far more than algorithmic trading development.

It showcases the design and implementation of a resilient financial software platform where execution correctness, fault tolerance, modular architecture, and disciplined risk management take priority over trading frequency.

The resulting application transforms what was previously a manually intensive workflow into a production-grade automation framework capable of operating continuously with minimal supervision.

Although originally designed for Bybit funding rate arbitrage, the underlying architecture is flexible enough to support future enhancements such as:

* Multi-exchange funding arbitrage
* Portfolio allocation
* Cross-exchange hedging
* Web dashboards
* Performance analytics
* Trade reporting
* Notification systems
* Distributed execution
* Institutional monitoring

The modular design ensures these capabilities can be added without significant architectural changes, making the platform a scalable foundation for more sophisticated quantitative trading systems.
