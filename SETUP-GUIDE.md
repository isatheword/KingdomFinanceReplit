# Kingdom Finance - Setup Guide for Base44

## Project Overview
Polygon-based Islamic DeFi ecosystem with:
- KDR Token minting (50,000 daily pool, gasless claims)
- Asset tokenization (0.25% fee)
- Staking vault (4 lock periods: 30/90/180/365 days)
- VIP tiers based on verified assets
- Token swapping via Kingdom Swap Router

## Deployed Contracts (Polygon Mainnet)
| Contract | Address |
|----------|---------|
| KDR Token | `0xcb7391773c4f030977dace82e70648bb75db133a` |
| Tokenization | `0x0d56486b6e4549c913fbb5afa975beff876338dd` |
| Staking Vault | `0x21703fe5f3fb206c411b36f8e9bbb0a901610df2` |
| KCP NFT V3 | `0xe51fbe3de28c0a6f5c3154bcfbe92afc53b38787` |
| Reward Engine V3 | `0xe67b38cb1994b9fb657466f3bd65c8fb5b42d9fc` |

## Tech Stack
- **Frontend**: React + TypeScript + Vite
- **UI**: shadcn/ui + Tailwind CSS
- **Blockchain**: wagmi + viem + RainbowKit
- **Backend**: Express.js + Drizzle ORM + PostgreSQL
- **Network**: Polygon Mainnet (chainId: 137)

## Required Environment Variables
```
DATABASE_URL=postgresql://...
POLYGON_SIGNER_PRIVATE_KEY=0x...
```

## Installation
```bash
npm install
npm run dev
```

## File Structure
```
client/src/
├── components/    # UI components
├── hooks/         # React hooks (blockchain, minting, staking)
├── lib/           # Utilities, contracts, web3 config
├── pages/         # Route pages
└── App.tsx        # Main app with routing

server/
├── services/      # Blockchain provider, key management
├── routes/        # API endpoints
└── index.ts       # Express server

shared/
├── abis/          # Contract ABIs
├── schema.ts      # Database schema
└── blockchain.ts  # Contract addresses

contracts/         # Solidity source files
```

## Key Files
- `client/src/lib/web3-config.ts` - RainbowKit + wagmi setup
- `shared/blockchain.ts` - All contract addresses
- `client/src/hooks/use-minting-engine.ts` - KDR claiming logic
- `client/src/hooks/use-staking.ts` - Staking vault hooks
- `client/src/hooks/use-tokenization.ts` - Asset tokenization hooks
