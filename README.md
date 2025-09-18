# StacksOracle Protocol

**Decentralized Prediction Markets Powered by Bitcoin Security**

---

## 📖 Overview

**StacksOracle** is a trustless prediction market protocol built on the **Stacks Layer 2** for Bitcoin.
It enables users to stake STX tokens on directional asset forecasts (e.g., price going *up* or *down*).
Outcomes are resolved by an oracle with full transparency, automated settlements, and proportional reward distribution.

This protocol is designed for:

* **Bitcoin Maximalists** – tapping into DeFi without leaving Bitcoin’s security model.
* **DeFi Innovators** – building on decentralized predictive intelligence.
* **Traders & Analysts** – leveraging market sentiment and profiting from accurate forecasts.

---

## 🌐 System Overview

At a high level, the system consists of:

1. **Market Creation**

   * Admin (protocol owner) deploys new prediction markets with parameters:
     asset name, start price, start block, and end block.

2. **User Participation**

   * Users submit predictions (*up* or *down*) along with a STX stake.
   * Stakes are pooled to form the **reward pot**.

3. **Oracle Resolution**

   * At market expiry, the oracle updates the market with the final price.
   * Market is marked as resolved and locked from further staking.

4. **Reward Distribution**

   * Winning participants claim proportional payouts based on their stake.
   * Protocol deducts a small platform fee (configurable, capped at 10%).

---

## 🏗 Contract Architecture

### Core Components

* **Markets**

  * Each market is uniquely identified by an ID.
  * Stores metadata: asset, price bounds, stakes, participants, status, resolution.

* **User Predictions**

  * Maps user addresses to their prediction and stake for a given market.
  * Includes flags for claim status and timestamp.

* **User Stats**

  * Tracks aggregate user performance across markets:
    total predictions, winnings, and losses.

* **Protocol Config**

  * Adjustable by contract owner: oracle address, minimum stake, fee percentage.
  * Supports pause/unpause functionality for safety.

---

### Contract Flow

```mermaid
flowchart TD
    A[Create Market] -->|Owner Only| B[Markets Registry]
    U[User Prediction] -->|Stake STX| B
    B -->|Pools Formed| C[Market Active]
    O[Oracle Resolution] -->|End Price| C
    C -->|Mark Resolved| D[Claim Winnings]
    D -->|Proportional Distribution| U
    D -->|Fee Deduction| F[Protocol Fees]
```

---

## ⚙️ Key Functions

* **Market Lifecycle**

  * `create-market` → deploys new market.
  * `make-prediction` → allows user to join market with STX stake.
  * `resolve-market` → oracle finalizes market outcome.
  * `claim-winnings` → distributes rewards to winners.

* **User Queries**

  * `get-market-details` → fetches live status and stats.
  * `get-user-prediction-details` → shows user stake & outcome.
  * `get-user-stats` → aggregates performance history.

* **Admin Controls**

  * `set-oracle-address`, `set-minimum-stake`, `set-platform-fee`.
  * `toggle-protocol-pause` → safety switch.
  * `withdraw-fees` → collects accrued fees.

---

## 🔐 Security & Assumptions

* **Oracle Trust Model** – Oracle must provide truthful final prices.
* **Protocol Safety** – Markets enforce minimum duration & valid pricing.
* **Funds Custody** – STX stakes are held in-contract until resolution.
* **Fee Transparency** – All fees are protocol-defined, capped, and visible.

---

## 📊 Example Workflow

1. **Owner creates market** → BTC/USD price from block X to Y.
2. **User A predicts "up"** with 100 STX.
3. **User B predicts "down"** with 200 STX.
4. **Oracle resolves** → BTC/USD moved up.
5. **User A claims winnings**:

   * Total pool = 300 STX.
   * Winning pool = 100 STX.
   * User A payout ≈ 300 STX - fees.
6. **Protocol fees** sent to owner wallet.

---

## 📑 Platform Stats

* Total markets created.
* Total trading volume.
* Fees collected.
* Contract STX balance.

---

## 🚀 Future Extensions

* Multi-asset support (cross-markets).
* Decentralized oracle integration.
* NFT-based prediction badges.
* Cross-chain prediction triggers.

---

## 📜 License

MIT License – Open for community use, modification, and extension.
