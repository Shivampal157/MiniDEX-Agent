# MiniDEX Agent — ATOS (Autonomous Token Orchestration System)

[

![License](https://img.shields.io/badge/License-MIT-green.svg)

](https://choosealicense.com/licenses/mit/)
[

![Network](https://img.shields.io/badge/Network-Sepolia-blue.svg)

]()
[

![Frontend](https://img.shields.io/badge/Frontend-Vercel-black.svg)

]()
[

![Filecoin](https://img.shields.io/badge/Storage-Filecoin-0090FF.svg)

]()
[

![Agents](https://img.shields.io/badge/Agents-5%20Running-brightgreen.svg)

]()

> Forked and deployed and originally built by [Shivam Pal](https://github.com/Shivampal157) 
## Overview

ATOS is a decentralized autonomous system combining an ERC-20 token lifecycle (Sepolia), an AMM-based DEX (MiniDEX), a multi-agent system built on libp2p, post-quantum cryptography (ML-KEM-768), and IPLD/CID-based state tracking.

## Architecture

\`\`\`
Frontend (React + Vercel)
        ↓
MetaMask / ethers.js
        ↓
Ethereum (Sepolia)
 ├── TokenA
 ├── TokenB
 └── MiniDEX (AMM x*y=k)
        ↓
Multi-Agent Layer (libp2p)
 ├── Deploy Agent
 ├── Monitor Agent
 ├── Report Agent
 ├── Liquidity Agent
 └── Analytics Agent
        ↓
Security Layer (ML-KEM + AES)
        ↓
Data Layer (IPLD + CID DAG)
\`\`\`

## Smart Contracts

| Contract | Address |
|---------|--------|
| TokenA | `0xF7a7...5ED` |
| TokenB | `0x95C5...761` |
| MiniDEX | `0x37b1...650` |

Functions: `addLiquidity`, `swap`, `removeLiquidity`, `getReserves`.

## Multi-Agent System

- Five agent roles communicate over a local libp2p TCP mesh
- Peer connections use the authenticated `/atos/1.0.0` protocol
- Heartbeat every 10s, failover after 30s
- State stored as an IPLD DAG (CID)

### Agent Roles

- **Deploy Agent** — contract deployment logging, PQC-encrypted broadcast, peer registration
- **Monitor Agent** — pool monitoring, heartbeat broadcast, low-liquidity alerts
- **Report Agent** — fault detection, auto takeover, system summary
- **Liquidity Agent** — ratio monitoring, imbalance detection, rebalance suggestions
- **Analytics Agent** — swap history, TVL calculation, report generation

## Quick Start

### Prerequisites

- Node.js 22
- npm 10+
- Git
- MetaMask and Sepolia ETH (only for testnet interaction)

### Installation

\`\`\`bash
git clone https://github.com/Shivampal157/MiniDEX-Agent.git
cd MiniDEX-Agent
npm install
npm install --prefix frontend
\`\`\`

### Configuration

\`\`\`bash
cp .env.example .env
\`\`\`

Fill in the placeholder values for the commands you plan to run. `SEPOLIA_PRIVATE_KEY` is only needed for Sepolia transactions/deployments — use a dedicated, minimally funded testnet account. Never commit `.env`, private keys, or generated files under `agents/keys/`.

### Run The Dashboard

\`\`\`bash
npm run dev
\`\`\`

Backend runs on port `3000`; frontend runs via Vite (check terminal for exact port).

### Verify The Repository

\`\`\`bash
npm run verify
\`\`\`

## Docker

\`\`\`bash
docker build --pull --tag minidex-agent:latest .
docker run --rm --init --env-file .env \
  --publish 4001-4005:4001-4005 \
  --publish 4101-4105:4101-4105 \
  minidex-agent:latest
\`\`\`

## Project Structure

\`\`\`
agents/       Multi-agent runtime, networking, security, and workflows
backend/      Express app, route groups, and Filecoin storage orchestration
config/       Environment loading and validation
contracts/    Solidity contracts
docs/         Security, deployment, and Filecoin documentation
frontend/     React dashboard
ignition/     Hardhat Ignition deployment module
schemas/      IPLD schemas
scripts/      Operational and validation scripts
test/, tests/ Contract, agent, and unit tests
\`\`\`

## Credits

This project is forked Deployed and maintained here by [Shivam Pal](https://github.com/Shivampal157).