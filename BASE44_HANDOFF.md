# Kingdom Finance - Complete Project Handoff for Base44

## 1. Executive Summary

Kingdom Finance is a **Polygon-based Islamic DeFi ecosystem** that enables:
- Daily KDR token minting with streak bonuses (gasless claiming)
- Real-world asset tokenization for VIP status
- Staking vault with multiple lock periods
- Token swapping with 0.3% Kingdom fees

**Live Domain**: app.theholykingdom.io

---

## 2. Smart Contract Addresses (Polygon Mainnet)

**⚠️ DO NOT CHANGE THESE - All deployed and operational**

| Contract | Address | Purpose |
|----------|---------|---------|
| KDR Token | `0xcb7391773c4f030977dace82e70648bb75db133a` | Native token (55M supply) |
| KCP NFT | `0xe51fbe3de28c0a6f5c3154bcfbe92afc53b38787` | Kingdom Citizenship Pass |
| Minting Engine | `0xe67b38cb1994b9fb657466f3bd65c8fb5b42d9fc` | Daily rewards distribution |
| Staking Vault | `0x21703fe5f3fb206c411b36f8e9bbb0a901610df2` | KDR staking with lock periods |
| Tokenization | `0x58e9078f3c5e3169c7e7431c86c2620e7f8d18ad` | Asset tokenization |
| Kingdom Swap Router | `0xfc98d84ee9a11214f39cb95d937f265df05fe77b` | Swap with 0.3% fee |
| Treasury (Gnosis Safe) | `0x7E6d2C1DA8bFC453F9F85B129A137DCeBaC0eBe0` | Fee collection |
| KCP Signer | `0x0A1B65Ea3c5aB51b280Be7EBE8dd70aF465Cb1A7` | Signs minting permissions |

---

## 3. Core Features

### 3.1 KDR Minting System
- **Daily Pool**: 50,000 KDR (Year 1-2), halves every 2 years
- **Gasless Claiming**: Users sign a message (free), backend records claim
- **Streak System**: +1% bonus per consecutive day (max 100%)
- **Milestone Bonuses**:
  - 7 days: +5 KDR
  - 30 days: +15 KDR
  - 90 days: +50 KDR
  - 365 days: +150 KDR
- **7-Day Unlock Gate**: Rewards unlock after 7-day streak
- **Requires**: Kingdom Citizenship Pass (KCP) NFT

### 3.2 Asset Tokenization
**Flow**:
1. User submits asset → Auto-approved
2. User tokenizes on-chain (pays 0.25% fee in KDR, max 250 KDR)
3. Appraiser verifies on-chain → VIP status updated

**Asset Types**:
- Real Estate, Vehicle, Jewelry, Art, Collectibles
- Equipment, Intellectual Property, Precious Metals, Other

### 3.3 VIP Tiers (Based on Verified Assets)
| Tier | Backing | Staking Multiplier | Fee Discount |
|------|---------|-------------------|--------------|
| Citizen | $0 | 1x | 0% |
| Silver | $1,000+ | 1.5x | 10% |
| Gold | $10,000+ | 2x | 25% |
| Kingdom Builder | $100,000+ | 3x | 50% |

### 3.4 Staking Vault
- Lock periods: 30, 90, 180, 365 days
- VIP multipliers apply to rewards
- Early withdrawal penalty

### 3.5 Token Swapping
- Kingdom Swap Router extracts 0.3% fee
- Routes through Uniswap V3
- 0.5% slippage protection

### 3.6 Referral Program
- Referrer gets: 50 KDR
- New user gets: 25 KDR welcome bonus

---

## 4. Tech Stack

### Frontend
- **Framework**: React 18 + TypeScript
- **Build**: Vite
- **Styling**: Tailwind CSS + shadcn/ui
- **State**: TanStack Query (React Query v5)
- **Routing**: Wouter
- **Web3**: wagmi + viem + RainbowKit
- **Forms**: React Hook Form + Zod

### Backend
- **Framework**: Express.js + TypeScript
- **Database**: PostgreSQL (Neon/Drizzle ORM)
- **Blockchain**: ethers.js for on-chain calls

### Blockchain
- **Network**: Polygon Mainnet (Chain ID: 137)
- **Contracts**: Solidity 0.8.28, UUPS Proxy pattern

---

## 5. Database Schema (PostgreSQL)

### Core Tables
- `users` - Wallet-based auth, NFT verification status
- `user_wallets` - Multiple wallets per user
- `currencies` - Token definitions (KDR, USDC, etc.)
- `wallets` - User token balances
- `transactions` - All transaction history

### Minting System
- `daily_claims` - One claim per user per day
- `user_streaks` - Streak tracking, milestone flags
- `minting_operations` - Minting operation records
- `active_citizens` - Daily claimant count
- `used_signatures` - Replay attack prevention

### Asset Tokenization
- `tokenized_assets` - Asset records with status flow
- `verification_attempts` - Admin verification audit log

### Referrals
- `referral_codes` - Unique codes per user
- `referrals` - Who referred whom, reward status

---

## 6. API Endpoints

### Minting
- `GET /api/minting/engine-status` - Check if engine operational
- `GET /api/minting/pending-rewards` - User's accumulated rewards
- `POST /api/minting/gasless-checkin` - Sign message to claim (no gas)
- `POST /api/minting/claim` - On-chain minting (requires gas)

### KCP NFT
- `GET /api/kcp/status` - Check if user has KCP
- `POST /api/kcp/sign-mint` - Get signature to mint KCP

### Tokenization
- `POST /api/vault/assets` - Submit asset for tokenization
- `GET /api/vault/assets` - Get user's assets
- `POST /api/vault/assets/:id/finalize` - Complete on-chain tokenization

### Admin (requires ADMIN_API_KEY header)
- `GET /api/admin/assets` - All assets
- `GET /api/admin/assets/pending` - Pending assets
- `POST /api/admin/verify` - Verify asset on-chain

---

## 7. Key Files to Share

### Configuration
```
shared/blockchain.ts          # Contract addresses, ABIs, token config
shared/schema.ts              # Database schema (Drizzle)
shared/abis/*.json            # Contract ABIs
```

### Smart Contracts
```
contracts/KhalifateDinarV2.sol
contracts/KhalifateStakingVault.sol
contracts/KhalifateTokenization.sol
contracts/KingdomSwapRouter.sol
```

### Frontend Core
```
client/src/App.tsx                    # Main app with routes
client/src/pages/minting.tsx          # Minting page
client/src/pages/vault.tsx            # Asset vault page
client/src/pages/wallet.tsx           # Wallet dashboard
client/src/pages/admin.tsx            # Admin panel

client/src/components/minting/kdr-minting-portal.tsx  # Minting UI
client/src/components/vault/asset-tokenization-wizard.tsx
client/src/components/wallet/*.tsx    # Wallet components
```

### Frontend Hooks
```
client/src/hooks/use-minting-engine.ts    # Minting logic
client/src/hooks/use-tokenization.ts      # Asset tokenization
client/src/hooks/use-staking.ts           # Staking vault
client/src/hooks/use-kingdom-swap.ts      # Swap logic
client/src/hooks/use-nft-verification.ts  # KCP check
client/src/hooks/use-token-balances.ts    # Live balances
```

### Backend
```
server/routes.ts              # All API endpoints
server/services/pgStorage.ts  # Database operations
server/services/blockchain.ts # On-chain interactions
server/db.ts                  # Database connection
```

---

## 8. Environment Variables

### Required Secrets
```
DATABASE_URL=postgresql://...
ADMIN_API_KEY=<secret-for-admin-endpoints>
```

### Optional (for on-chain operations)
```
POLYGON_RPC_URL=https://polygon-mainnet.g.alchemy.com/v2/...
KCP_SIGNER_PRIVATE_KEY=<for signing minting permissions>
```

---

## 9. Business Logic Details

### Daily Pool Distribution
```
dailyPool = 50000  // Year 1-2
baseReward = dailyPool / actualClaimantsToday
streakBonus = min(currentStreak, 100) / 100  // 1% per day
milestoneBonus = getMilestoneReward(streak)
finalReward = baseReward * (1 + streakBonus) + milestoneBonus
```

### Tokenization Fee
```
feePercent = 0.25%  // 0.0025
feeInKDR = assetValueUSD * feePercent
cappedFee = min(feeInKDR, 250)  // Max 250 KDR
// Uses 1 KDR = $1 USD assumption
```

### VIP Tier Calculation
```
totalVerifiedValue = sum(verified assets' estimatedValue)
if (totalVerifiedValue >= 100000) tier = "Kingdom Builder" (3x)
else if (totalVerifiedValue >= 10000) tier = "Gold" (2x)
else if (totalVerifiedValue >= 1000) tier = "Silver" (1.5x)
else tier = "Citizen" (1x)
```

---

## 10. Known Issues & Improvements Needed

1. **Admin Panel Auth**: Requires republish to sync ADMIN_API_KEY to production
2. **RPC Connectivity**: Sometimes shows "JsonRpcProvider failed" - need better failover
3. **On-chain Minting Engine**: Engine contract not fully operational for on-chain claims
4. **Asset Verification**: Admin verification flow needs UX polish
5. **Mobile Responsiveness**: Some components need mobile optimization

---

## 11. Design Philosophy

- **Royal Aesthetic**: Gold/silver gradients, dark theme, Islamic finance principles
- **Gasless First**: Minimize gas costs for users through signature-based claims
- **Real Data Only**: No mock data in production
- **Industry Standards**: Mirror approaches from Securitize, RealT, Uniswap

---

## 12. Quick Start for Development

```bash
# Install dependencies
npm install

# Set up database
npx drizzle-kit push

# Start dev server
npm run dev
```

Server runs on port 5000 (frontend and backend same port).

---

## Contact & Resources

- **Polygon Scan**: https://polygonscan.com/address/0xcb7391773c4f030977dace82e70648bb75db133a
- **KDR Token**: Verified on PolygonScan
- **Current Live URL**: https://app.theholykingdom.io

---

*Document generated: December 6, 2025*
