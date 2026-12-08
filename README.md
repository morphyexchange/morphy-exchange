# MORPHY EXCHANGE — BNB Smart Chain Integration & Public Specs

Official public integration configuration and architecture documentation for **MORPHY EXCHANGE** (https://morphy.exchange) on **BNB Smart Chain (BSC Mainnet, Chain ID: 56)**.

## Overview
MORPHY EXCHANGE is a 100% non-custodial cross-chain cryptocurrency exchange supporting native **BNB**, BEP-20 tokens on **BNB Smart Chain**, and 1,100+ verified assets across 50+ networks with zero accounts, zero sign-ups, and zero deposits.

## BNB Smart Chain (BSC) Architecture
- **Network:** BNB Smart Chain Mainnet (`Chain ID: 56`)
- **Verified BSC Routing Contracts:**
  - Relay Depository (BSC): `0x4cD00E387622C35bDDB9b4c962C136462338BC31`
  - Mayan Forwarder (BSC): `0x337685fdaB40D39bd02028545a4FfA7D287cC3E2`
- **6-Boundary Non-Custodial Security:**
  - Enforces strict 1-wei **Exact-Amount Approvals** on BEP-20 tokens (zero infinite allowances).
  - Client-side transaction firewall blocks EIP-7702 account delegation and blind signatures.
  - **Smart Gas Guard** automatically reserves native BNB for network gas fees.
- **Full Technical Specification:** https://morphy.exchange/llms-full.txt
