# FomoRush: When Game Theory Meets the TON Blockchain

*A deep dive into the decentralized social experiment where time, strategy, and community collide.*

---

## The Clock Is Always Ticking

Picture this: a prize pool worth hundreds of TON sits in a smart contract. A countdown timer shows 4 minutes and 12 seconds. Every few seconds, someone activates a key — adding 30 seconds to the clock, taking a slice of dividends, and pushing 37% of their payment into the pot.

The question isn't whether the round will end. It's *when*, and *who* will be holding the keys when it does.

This is **FomoRush** — a decentralized game and social experiment built on The Open Network (TON). It combines game theory, on-chain mechanics, and genuine community dynamics into something that feels part game show, part economic simulation, and part psychological experiment.

No centralized operator flips switches. No backroom decisions. Every rule — from dividend splits to jackpot odds to referral payouts — is enforced by audited smart contracts written in FunC.

---

## What Makes FomoRush Different

Most "Web3 games" are traditional games with a token stapled on. FomoRush inverts that: the game *is* the token economy, and the economy *is* the game.

### Fully On-Chain Logic

The MainGame contract orchestrates rounds, stages, timer reductions, and pot distribution. UserGameWallet contracts track each player's keys, spending, dividends earned, and referral relationships. There is no off-chain server deciding outcomes.

### A Real Social Experiment

FomoRush explicitly tests human behavior under time pressure and resource constraints. The name isn't marketing — it's the mechanism. As timers shrink from 24 hours toward 30 minutes over the course of a round, the fear of missing out becomes a measurable force driving activations, referrals, and strategic positioning.

### Transparent Tokenomics

The FRSH token (50 million supply, hard-capped) connects players to the ecosystem through staking. Six percent of every key activation and ten percent of round-end prize pools flow into the staking pool, creating passive income for FRSH holders proportional to ecosystem activity.

---

## How the Game Works

### Keys and Activations

The primary action is **key activation**. Each activation:

- Adds **30 seconds** to the round timer
- Costs TON according to a bonding curve (price increases with total keys activated)
- Distributes value across multiple pools simultaneously

**Value distribution per activation:**

| Allocation | Percentage | Purpose |
|------------|------------|---------|
| Dividends | 43% | Paid to existing key holders (capped at 2x their spend) |
| Prize Pool | 37% | Grows the round's main pot |
| Referrals | 10% | Reward for invited players (or jackpot if no referrer) |
| Staking Pool | 6% | FRSH staker rewards |
| Community | 2% | Community development |
| Next Round | 1% | Seeds future rounds |
| Jackpot | 1% | Jackpot pool funding |

### The Shrinking Timer

Rounds don't run forever. The maximum timer **decreases over time**:

- Starts at **24 hours**
- Every 24 hours, max timer drops by **4 hours** (until 4h floor)
- Then drops by **30 minutes** every 4 hours (until 30-minute floor)

This creates escalating urgency. Early-round strategy differs fundamentally from endgame play.

### Early-Activation Boost

To reward momentum at round start, the contract applies temporary **effective key multipliers**:

- First boosted activation: keys count as **2x** for dividend calculations
- Second boosted activation: **1.5x**
- Then returns to normal

Crucially, timer extensions always reflect *actual* keys — the boost affects reward accounting, not clock manipulation.

---

## Round Lifecycle: Three Stages

### Stage 1 — Active Play

Players activate keys, earn dividends, invite referrals, and chase jackpots. Dividends can be withdrawn up to the 2x cap (you cannot earn more in dividends than twice what you spent on activations).

**Restrictions during early rounds (<1000 TON total activations):**
- No consecutive activations by the same player
- Single activation limit of 20 TON

### Stage 2 — Rewards & Registration (2 Days)

The timer has hit zero. Players who **haven't reached their 2x dividend cap** can register their keys for Stage 3 rewards. Those who maxed out dividends during Stage 1 are ineligible — a deliberate design choice that rewards patient capital over aggressive extraction.

Unclaimed dividends from Stage 2 redistribute to registered participants in Stage 3.

### Stage 3 — Distribution (1 Day)

Registered key holders receive **22.5% of the pot** plus redistributed unclaimed dividends, proportional to their key count.

**Full pot distribution at round end:**

| Recipient | Share |
|-----------|-------|
| Last key activator | 48% |
| Registered key holders (Stage 3) | 22.5% |
| Next round's pot | 17.5% |
| Staking pool | 10% |

The last activator takes nearly half. That's not a bug — it's the core tension that makes every final-minute activation a high-stakes decision.

---

## The Jackpot: Luck Levels and On-Chain Randomness

Every key activation triggers a jackpot check using verifiable on-chain randomness (derived from logical time, contract balance, and address entropy).

**How it works:**

1. Your activation size maps to a **luck level** (1–20, capped)
2. A random check determines if you hit
3. If you win, you receive a percentage of the jackpot pool based on your luck level

Higher activations = higher luck levels = larger potential payout shares (Level 20 pays 70% of the pool on a hit). Average hit rate: approximately **1 in 262 activations**.

When a player has no referrer, the 10% referral allocation redirects to the jackpot — growing the pool organically.

---

## FRSH Token: Ecosystem Participation

### Token Sale Structure

| Stage | Price (TON) | Advantage |
|-------|-------------|-----------|
| 1 | 0.005 | Lowest entry |
| 2 | 0.015 | 3× Stage 1 |
| 3 | 0.035 | 7× Stage 1 |
| 4 | 0.05 | Final tier (10× Stage 1) |

48 million FRSH sold across stages. 2 million reserved for promos and bonus events. Hard cap enforced. Price floor protection ensures prices never decrease between stages.

### Staking Cycles

FRSH staking operates on **9-day cycles**:

- **Days 1–2:** Deposit phase
- **Days 3–7:** Lock and accumulation
- **Days 8–9:** Withdrawal phase

Rewards are proportional to your staked share and scale with ecosystem activity. Unclaimed dividends redistribute to active stakers.

---

## Referral System: Growth Built Into the Protocol

Referrals aren't a marketing afterthought:

- **10%** of each referred player's activation goes to the referrer
- Referrer is set on **first activation only** — immutable
- **Self-referral is blocked** at the smart contract level via address validation
- No referrer? Allocation flows to the jackpot

This creates authentic viral mechanics without sybil vulnerabilities.

---

## Security and Trust

FomoRush addresses the primary concerns of on-chain gaming:

- **AI-audited smart contracts** with public audit reports
- **Open-source codebase** on GitHub (github.com/fomorushapp/fomorush)
- **Checks-Effects-Interactions** pattern throughout
- **Input validation** and sender verification on all operations
- **Dividend cap (2x rule)** prevents runaway extraction
- **Hard cap and price floor** on FRSH prevent inflationary minting
- **Bounce handling** for cross-contract communication failures

Contract addresses are publicly listed in the whitepaper for independent verification.

---

## Who Is FomoRush For?

**Strategists** who enjoy game-theoretic decision-making under pressure will find depth in timing activations, managing dividend caps, and positioning for Stage 3 registration.

**Passive participants** can stake FRSH and earn TON dividends from ecosystem activity without active gameplay.

**Community builders** benefit from the built-in referral system that rewards genuine growth.

**TON ecosystem enthusiasts** get a native game that showcases FunC smart contract capabilities and Telegram Mini App integration.

---

## Getting Started

1. **Play the game:** Open t.me/fomorush_bot in Telegram
2. **Read the whitepaper:** fomorush.io/whitepaper.pdf
3. **Join the community:** t.me/FOMORUSHOFFicialCHANNEL
4. **Verify the contracts:** github.com/fomorushapp/fomorush

---

## Final Thoughts

FomoRush asks a question most games avoid: *What do humans do when the clock is running out and real value is on the line?*

The answer plays out in real time, on-chain, every round. There are no NPCs. No scripted endings. Just smart contracts, a shrinking timer, and a community deciding — second by second — whether to extend the game or let someone else win.

The experiment is live. The timer is ticking.

---

**References:**
- FomoRush Whitepaper: https://fomorush.io/whitepaper.pdf
- GitHub Repository: https://github.com/fomorushapp/fomorush
- Telegram Bot: https://t.me/fomorush_bot
- Official Channel: https://t.me/FOMORUSHOFFICIALCHANNEL

*This article is for informational purposes only and does not constitute financial advice. Participation in FomoRush is voluntary and at your own risk. Always conduct your own research and comply with local regulations.*
