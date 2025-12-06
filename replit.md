# Overview

This project is a full-stack Polygon-based cryptocurrency wallet application with a React frontend and Express.js backend. It supports multiple tokens including WETH, WBTC, KDR, MATIC, USDC, USDT, and DAI. Key features include portfolio management, token swapping via Kingdom Swap Router, transaction history, a KDR minting portal with a daily shared pool, and an asset tokenization platform with administrative approval. The business vision is to provide a comprehensive and secure platform for managing digital assets on the Polygon network, with a focus on real-world asset tokenization and a rewarding user experience.

# User Preferences

Preferred communication style: Simple, everyday language.

**Design Philosophy**: When seeking solutions, always research how industry leaders handle the same problem first (e.g., Securitize, RealT, Masterworks for tokenization; Uniswap, Aave for DeFi). Goal is to match or exceed their approach.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript (Vite build tool)
- **UI**: shadcn/ui (Radix UI primitives), Tailwind CSS (dark theme, gold/silver gradients)
- **State Management**: TanStack Query (React Query)
- **Routing**: Wouter
- **Form Handling**: React Hook Form with Zod validation

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **API**: RESTful API
- **Data Layer**: Drizzle ORM with PostgreSQL
- **Session Management**: In-memory (interface for database migration)
- **Error Handling**: Centralized middleware

## System Design
- **Wallet Management**: Supports WETH, WBTC, KDR, MATIC, USDC, USDT, DAI.
- **Token Swapping**: Integrated with Kingdom Swap Router (0.3% fees), automatic market-rate calculations, 0.5% slippage protection, on-chain confirmation.
- **KDR Minting**:
    - **Mechanism**: On-chain via CitizenRewardEngine smart contract (Polygon Mainnet).
    - **Daily Pool**: 50,000 KDR (Year 1-2), halving every two years.
    - **Rewards**: Daily pool division, streak bonuses (1% per day up to 100%), milestone rewards (7, 30, 90, 365 days).
    - **Gasless Claiming**: Users sign messages for daily check-ins; pending rewards accumulate.
    - **Unlock Gate**: 7-day unlock period for rewards to prevent immediate selling.
- **Asset Tokenization**:
    - **Process**: Streamlined industry-standard flow (like Securitize, RealT, Masterworks):
      1. User submits asset → Auto-approved after validation
      2. User tokenizes on-chain (pays 0.25% fee) → Status: "tokenized"
      3. Appraiser verifies on-chain (single manual step) → Status: "verified" → VIP backing updated
    - **Fee**: 0.25% on-chain tokenization fee paid in KDR, capped at 250 KDR max (1 KDR = $1 USD peg assumed).
    - **Unit Handling**: Asset values entered in USD, converted to KDR using 1:1 peg; all on-chain values use 18 decimals.
    - **Balance Preflight**: UI shows required fee (with cap indicator), current KDR balance, and disables button if insufficient.
    - **Asset Types**: Dropdown with 9 predefined categories (Real Estate, Vehicle, etc.) passed to contract.
    - **VIP Tiers**: Based on verified on-chain backing value ($1K, $10K, $100K) with reward multipliers (1.5x, 2x, 3x).
    - **Admin Panel**: Two-tab system - Tokenization (auto-approved, reject for spam) + Verify (on-chain appraiser verification).
- **Staking Vault**: KDR staking with 4 lock periods (30/90/180/365 days) and VIP multipliers.
- **Referral Program**: 50 KDR for referrer, 25 KDR welcome bonus.
- **Security**: Signature replay protection (backend tracking), rate limiting (3 req/5min signatures, 100 req/min API), environment validation, PostgreSQL persistent storage, RPC failover (4 Polygon endpoints), Admin API key authentication.
- **UI/UX**: "Royal" aesthetic with gold/silver gradients, triumphant sound effects and animated banners for successful claims.

## Database Schema
- **currencies**: Token definitions.
- **wallets**: User wallet balances.
- **transactions**: All transaction records with extended details:
  - Core: id, userId, fromWalletId, toWalletId, currencyId, amount, fee, txHash, status, type
  - Swap: toCurrencyId, toAmount
  - Extended: direction (in/out), counterpartyAddress, network, chainId, gasFee, nonce, method, blockNumber, usdValueAtTx, memo, errorMessage
- **minting_operations**: KDR minting specifics.
- **user_streaks**: Tracks daily minting streaks and bonuses.
- **tokenized_assets**: Asset tokenization records with status flow (pending → approved → tokenized → verified).
- **used_signatures**: Prevents signature replay attacks.

# External Dependencies

## Core Framework Dependencies
- **@tanstack/react-query**: Server state management
- **drizzle-orm**: TypeScript ORM
- **@neondatabase/serverless**: PostgreSQL driver
- **wouter**: React routing

## UI and Styling
- **@radix-ui/***: Accessible UI primitives
- **tailwindcss**: CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library

## Blockchain Integration
- **wagmi**: React hooks for Ethereum
- **viem**: TypeScript library for Ethereum
- **@rainbow-me/rainbowkit**: Wallet connection UI
- **ethers**: Ethereum library

## Development and Build Tools
- **vite**: Build tool and development server
- **typescript**: Static type checking
- **esbuild**: JavaScript bundler

## Form and Validation
- **react-hook-form**: Form library
- **@hookform/resolvers**: Validation resolvers
- **zod**: Schema validation
- **drizzle-zod**: Drizzle/Zod integration

## Utilities
- **date-fns**: Date utility library
- **clsx**: className utility
- **cmdk**: Command palette component