# Realty

Real estate asset tokenization platform on Algorand built with Reach smart contracts, Next.js, and TypeScript.

## Overview

Realty models fractional and tokenized real estate ownership on the Algorand blockchain. Smart contracts written in Reach (`smartcontract/index.rsh`) handle on-chain asset state and escrow transitions, while the Next.js frontend connects through `@reach-sh/stdlib` and Firebase for off-chain listing metadata.

## Architecture

- **Smart contracts (`smartcontract/`):** Reach contract source (`index.rsh`), compiled artifacts (`build/`), and contract runner (`index.mjs`) targeting Algorand.
- **Frontend (`pages/`, `Components/`, `context.tsx`):** Next.js 12, React 18, TypeScript, Material UI, and Framer Motion for property listings and wallet interactions.
- **Off-chain metadata (`data/`, `helper/`):** Firebase integration for property records and media.

## Local setup

```bash
yarn install
yarn dev
```

Compile the Reach smart contract:

```bash
cd smartcontract
./reach compile
```
