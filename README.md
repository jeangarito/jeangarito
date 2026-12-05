# Hi, I'm Jotax (@Jinox51) 👋

I build **bots, scrapers and servers that run 24/7**, mostly around Solana and crypto data.
Everything below is something I already built and run myself.

## What I can build for you

| Service | What you get | Where I've done it |
|---|---|---|
| **Telegram alert bots** | Alerts when a wallet buys or sells, a token launches, a price or volume moves, sent to your chat or group | My copy trader sends its alerts to Telegram |
| **Real-time scrapers & data pipelines** | Live on-chain or website data, saved to a database or CSV, cleaned and ready to use | A recorder that has logged **35M+ pump.fun trades** and **300k+ tokens** on Solana mainnet |
| **Linux VPS setup & hardening** | Server set up and locked down (SSH keys, firewall, services that restart on their own, memory limits), with your bot running on it | My own bots and API run on Hetzner and Oracle Cloud with systemd, cron jobs and HTTPS |
| **Custom scripts & APIs** | Automation, dashboards, small APIs, paid API endpoints | A pay-per-call API with USDC through x402, and a live stats page |

## Projects

### [Jotaxiom](https://github.com/jeangarito/Jotaxiom) · public
Research on Solana memecoin launches, built on my own pump.fun recorder.
- Live websocket listener that decodes every token creation, trade and migration.
- **Launch Data API** that AI agents pay per call in USDC (x402), plus free live stats pages.
- **Launch Survival**: joins my on-chain data with the CoinGecko API to see which launches are still traded a week later. Built for the CoinGecko × Superteam hackathon.
- Python · websockets · FastAPI · cron · 42 tests.

### Memecoin Copytrader · private (demo on request)
Finds Solana wallets worth copying and copies them with a realistic paper-trading bot.
- Analyzes 30 days of each wallet's history (Helius, GMGN) and filters out snipers, bots and insiders.
- Simulates fills at real prices, with latency, slippage and partial exits.
- Web dashboard, Telegram alerts, SQLite, runs 24/7 under systemd.
- TypeScript · Node.js · Fastify · Solana web3.js · Vitest.

## Stack
**Languages:** Python, TypeScript / Node.js, Bash
**Data & APIs:** Solana RPC and websockets, Helius, Jupiter, CoinGecko, GMGN, Telegram Bot API, REST, x402
**Infra:** Linux, systemd, cron, SQLite, Hetzner, Oracle Cloud

## How I work
- **50% upfront**, the rest on delivery. PayPal or USDC.
- You get the code and short instructions to run it.
- Trading bots start in **paper mode** (no real money) until you've seen the numbers.
- **I never ask for your private keys or seed phrase.** Bots that need to sign transactions use a wallet you create and fund yourself.

## Contact
DM me on X: **[@Jinox51](https://x.com/Jinox51)**. Tell me what you need and I'll send a quote.
