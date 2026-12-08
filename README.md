# Tollgate: Machine Pay Agent

**AI agents can already pay for data. This one pays for electricity.**

[![Demo video](https://img.shields.io/badge/Demo-video-10b981)](https://youtu.be/1W35Q_In-TI)
[![Devpost](https://img.shields.io/badge/Devpost-Tollgate-003e54)](https://devpost.com/software/tollgate-machine-pay-agent)

Built during the University Blockchain Conference Hackathon 2026 (Nov 12–20, 2026).

## What it does

Machines are starting to do real work on their own: delivery robots, drones, EV fleets. But the moment one needs to buy something, like a few minutes of charging, a person has to step in with a card or an app.

Tollgate is an autonomous payment agent for machines. In the demo, a simulated delivery robot notices its battery is low, finds a pay-to-power charging dock, and gets back an x402 `402 Payment Required` price. The agent decides whether the price is acceptable, pays in USDC on Solana devnet, and the dock powers on only after the payment settles.

Every payment passes through guardrails enforced in code, not by the AI:

- A per-payment cap and a rolling 24-hour budget
- An allowlist for payee, network and asset
- A price-tamper check: the 402 amount must match the advertised price
- Human approval above a threshold, by dashboard or by voice
- A rate limit and a kill switch

A live dashboard shows the robot, the docks, the budget and each payment. The robot says its decisions out loud, and the operator can approve, deny, pause or resume by voice. Voice can never raise limits or start a payment.

## Demo

- Video: https://youtu.be/1W35Q_In-TI
- Devpost: https://devpost.com/software/tollgate-machine-pay-agent

## Proof

Confirmed payments on Solana devnet. Each one is `finalized` with no error.

| Transaction (Solana Explorer) | Slot | What it is |
| --- | --- | --- |
| [`5v7LxX75…mJp3sedP`](https://explorer.solana.com/tx/5v7LxX75mgvzQCm1Cz318Xf9L39iZwa6UowMETRUjdPeZjhPWb16rdh7Gs3vjyTsHcK7Pi9giGkZjJGbmJp3sedP?cluster=devnet) | 521,781,762 | Autonomous payment, no approval needed. This is the cycle shown in the demo video. |
| [`5BHn57Hb…Nukxmoym`](https://explorer.solana.com/tx/5BHn57Hb7kAAuAvXRGNoN5wx5LqwPepFq6vXQTWVhKNvmrXca1sejpyePetKfxeApWBm2XedC5TJJeSNukxmoym?cluster=devnet) | 521,786,751 | Payment approved by voice, also in the demo video. |
| [`4pYNfXNo…yfkWV73j`](https://explorer.solana.com/tx/4pYNfXNoXe1hUvqNnCcWWCNczGHcYuL4ZNfB2faZUzK4hieHS3y45qNaPZf9pCv5e7u7wqvxnwAS7AiPyfkWV73j?cluster=devnet) | 521,782,092 | The next autonomous cycle of the same run. |
| [`4cPw27u5…tz83nmes`](https://explorer.solana.com/tx/4cPw27u5EMD1H9M9YMkXXyZAPx6adacSKB1VnRqLRDcqwyifYzL2shoW3eAwG5cExWquwKefiyayX5xftz83nmes?cluster=devnet) | 521,688,035 | An earlier example payment. |

## Scope

The robot and the charging docks are simulated, and everything runs on Solana devnet with devnet USDC. No mainnet funds are involved.

This repository is a showcase. The source code is not public.

© 2026 Sentrum Ten LLC. All rights reserved.  
Contact: info@sentrumten.com
