 Records used_signature in database
   - Verifies KCP ownership
   - Calculates reward: (dailyPool / activeCitizens) × (1 + streakBonus%)
   - Creates pending claim in daily_claims table
   - Updates streak in user_streaks table
8. Frontend shows success: "25,000 KDR recorded (1 day streak)"
9. Rewards accumulate in database (LOCKED until day 7)
```

### Flow 3: Citizen → Unlock & Claim (Day 7+)

```
1. User reaches 7-day streak
2. Frontend calls /api/minting/pending-rewards → isUnlocked: true
3. UI shows "Rewards Unlocked!" with claim option
4. User clicks "Claim Rewards"
5. Frontend calls engine.claim(tokenId) on-chain
6. User pays small gas fee (~$0.03-0.30)
7. Engine mints accumulated KDR to user's wallet
8. Backend updates claim status to "completed"
```

---

## Database Schema

```typescript
// shared/schema.ts

// Users - wallet-based authentication
users = {
  id: varchar (UUID),
  primaryWalletAddress: text (unique),
  nftVerified: boolean (default: false),
  nftTokenId: text,
  nftLastCheckedAt: timestamp,
  kcpSignatureIssued: boolean,
  kcpSignatureIssuedAt: timestamp,
  kcpNonce: decimal (default: 1),  // Increments for each signature request
  createdAt: timestamp,
  updatedAt: timestamp
}

// User streaks - tracks minting streaks
userStreaks = {
  id: varchar (UUID),
  userId: varchar (FK → users),
  currentStreak: decimal (default: 0),
  longestStreak: decimal (default: 0),
  lastMintDate: timestamp,
  totalMints: decimal (default: 0),
  streakBonus: decimal (default: 0),  // 0-100%
  milestone7Claimed: boolean,
  milestone30Claimed: boolean,
  milestone90Claimed: boolean,
  milestone365Claimed: boolean,
  createdAt: timestamp,
  updatedAt: timestamp
}

// Daily claims - pending gasless claims
dailyClaims = {
  id: varchar (UUID),
  userId: varchar (FK → users),
  claimDate: text (YYYY-MM-DD),  // Unique per user per day
  amount: decimal,
  status: text (pending | completed | failed),
  txHash: text,
  createdAt: timestamp,
  completedAt: timestamp
}

// Used signatures - replay protection
usedSignatures = {
  id: varchar (UUID),
  userId: varchar (FK → users),
  signatureHash: text,  // keccak256(signature)
  claimDate: text (YYYY-MM-DD),
  createdAt: timestamp
}
```

---

## Key Backend Routes

### `/api/kcp/sign` (POST)
**Purpose**: Generate signed message for KCP minting
```typescript
Request: { user: "0x..." }
Response: { signature, nonce, expires, signer }

Signature format:
dataHash = keccak256(abi.encodePacked(
  CONTRACT_ADDRESSES.KCP,  // Contract address
  137,                      // Chain ID (Polygon)
  user,                     // User address
  nonce,                    // Unique nonce from DB
  expiry                    // 24 hours from now
))
signature = signer.signMessage(ethers.getBytes(dataHash))
```

### `/api/minting/gasless-checkin` (POST)
**Purpose**: Record daily check-in without gas fees
```typescript
Request: { signature, message }
// message = "Claim daily KDR reward\nWallet: {address}\nTimestamp: {ts}"

Response: {
  success: true,
  claimId: "uuid",
  reward: 25000,  // KDR amount
  streak: 1,
  streakBonus: 0,
  milestoneBonus: 0,
  status: "pending_onchain"
}

Security checks:
1. Recover signer from signature
2. Verify signer matches wallet in message
3. Verify timestamp within 5 minutes
4. Check signature hash not already used today
5. Verify KCP ownership on-chain
6. Check not already claimed today
```

### `/api/minting/pending-rewards` (GET)
**Purpose**: Get accumulated rewards with unlock status
```typescript
Request: ?walletAddress=0x...

Response: {
  pendingClaims: [...],
  totalPendingReward: 50000,
  isUnlocked: false,        // true when streak >= 7
  daysUntilUnlock: 6,
  currentStreak: 1,
  opportunityCost: {
    streakBonusIfContinue: 7,  // +7% in next 7 days
    nextMilestone: { days: 7, reward: 5 },
    potentialDailyReward: 26750
  },
  claimableNow: false,
  engineStatus: "operational"
}
```

---

## Smart Contract ABIs

### KCP NFT (ERC721A Soulbound)
```javascript
// Key functions
claimCitizenship(nonce, expiry, signature)  // Mint KCP with backend signature
balanceOf(owner) → uint256
tokenOfOwnerByIndex(owner, index) → uint256
totalCitizens() → uint256
hasMinted(address) → bool
getCitizenInfo(user) → (tokenId, uri)
```

### CitizenRewardEngine
```javascript
// Key functions
claim(tokenId)  // Claim daily reward (requires gas)
getStreakInfo(tokenId) → (streak, longest, bonusPercent, lastClaim, canClaim)
getCurrentPoolInfo() → (dailyPool, totalCitizens, baseShare)
getTokenIdOf(user) → uint256

// Events
Claimed(claimer, tokenId, dayIndex, totalReward, newStreak)
Milestone(tokenId, milestone, bonus)
StreakReset(tokenId, oldStreak)
```

### KDR Token (ERC20)
```javascript
balanceOf(owner) → uint256
getDailyLimit() → uint256  // Current daily pool (50,000 KDR)
lockedForCitizens() → uint256  // Vault remaining
```

---

## Frontend Hooks

### `use-kcp-mint.ts`
```typescript
const { mint, loading } = useKCPMint();

// Flow:
// 1. Request signature from /api/kcp/sign
// 2. Call KCP.claimCitizenship(nonce, expiry, signature)
// 3. Poll /api/kcp/status until verified
// 4. Update React Query cache
```

### `use-minting-engine.ts`
```typescript
const engine = useMintingEngine();

// Returns:
{
  hasKCP: boolean,
  tokenId: number,
  dailyPool: number,          // 50,000 KDR
  totalCitizens: number,
  baseShare: number,
  currentStreak: number,
  streakBonusPercent: number,
  canClaimToday: boolean,
  
  // Gasless claiming
  gaslessClaimReward: () => Promise,
  isGaslessClaimPending: boolean,
  
  // On-chain claiming (after unlock)
  claimReward: () => void,
  isClaimPending: boolean,
  
  // Unlock status
  isRewardsUnlocked: boolean,
  daysUntilUnlock: number,
  totalPendingReward: number,
  opportunityCost: {...}
}
```

---

## Reward Calculation

```
dailyPool = 50,000 KDR (Year 1-2)
           25,000 KDR (Year 3-4)
           12,500 KDR (Year 5-6)
            6,250 KDR (Year 7+)

baseShare = dailyPool / activeCitizens

streakBonus = min(currentStreak, 100) / 100  // 1% per day, max 100%

milestoneBonus = 
  Day 7:   +5 KDR
  Day 30:  +15 KDR
  Day 90:  +50 KDR
  Day 365: +150 KDR

finalReward = baseShare × (1 + streakBonus) + milestoneBonus

Example (1 citizen, day 1):
  baseShare = 50,000 / 1 = 50,000 KDR
  streakBonus = 0%
  milestoneBonus = 0
  finalReward = 50,000 KDR

Example (2 citizens, day 100):
  baseShare = 50,000 / 2 = 25,000 KDR
  streakBonus = 100% (capped)
  milestoneBonus = 0 (already claimed)
  finalReward = 25,000 × 2 = 50,000 KDR
```

---

## Security Features

### Signature Replay Prevention
1. **Nonce tracking**: Each signature request increments `kcp_nonce` in database
2. **Signature hash storage**: `used_signatures` table tracks used hashes per day
3. **Timestamp validation**: Signed messages expire after 5 minutes
4. **On-chain protection**: KCP contract has `usedDigests` mapping

### Rate Limiting
- Signature endpoint: 3 requests per 5 minutes
- API endpoints: 100 requests per minute

### Signature Verification Flow
```
1. User signs: "Claim daily KDR reward\nWallet: {address}\nTimestamp: {ts}"
2. Backend recovers signer using ethers.verifyMessage()
3. Backend verifies recovered address matches wallet in message
4. Backend checks signature hash hasn't been used today
5. Backend records signature hash BEFORE processing claim
```

---

## Environment Variables

```bash
# Required
DATABASE_URL=postgresql://...
KCP_SIGNER_PRIVATE_KEY=0x...  # Backend signer for KCP signatures

# Optional
POLYGON_RPC_URL=https://polygon-rpc.com
```

---

## File Structure

```
├── shared/
│   ├── blockchain.ts      # Contract addresses, ABIs, chain config
│   ├── schema.ts          # Database schema (Drizzle ORM)
│   └── abis/
│       ├── kdr.json       # KDR Token ABI
│       ├── kcp.json       # KCP NFT ABI
│       └── engine.json    # CitizenRewardEngine ABI
│
├── server/
│   ├── routes.ts          # API endpoints
│   ├── services/
│   │   ├── pgStorage.ts   # PostgreSQL storage with 7-day unlock logic
│   │   ├── blockchain.ts  # On-chain interactions
│   │   └── keyProvider.ts # Secure key management
│   └── utils/
│       ├── logger.ts      # Pino logging
│       ├── rateLimiter.ts # Rate limiting
│       └── errors.ts      # Error handling
│
├── client/src/
│   ├── hooks/
│   │   ├── use-kcp-mint.ts      # KCP minting logic
│   │   ├── use-minting-engine.ts # Daily claiming logic
│   │   └── use-nft-verification.ts
│   ├── components/
│   │   └── minting/
│   │       └── kdr-minting-portal.tsx
│   └── lib/
│       └── web3-config.ts       # Wagmi + RainbowKit config
```

---

## Key Configurable Parameters

| Parameter | Location | Current Value |
|-----------|----------|---------------|
| Unlock days | `server/services/pgStorage.ts:717` | 7 |
| Daily pool | Smart contract | 50,000 KDR |
| Max streak bonus | Smart contract | 100% |
| Signature expiry | `server/routes.ts:196` | 24 hours |
| Message expiry | `server/routes.ts:425` | 5 minutes |

---

## Testing Checklist

- [x] KCP minting with backend signature
- [x] Gasless daily check-in
- [x] Streak tracking (database)
- [x] Signature replay prevention
- [x] 7-day unlock gate UI
- [x] Engine authorization on KDR
- [ ] On-chain claim after 7-day streak (Dec 3, 2025)

---

## Production Readiness

| Category | Status |
|----------|--------|
| Database | ✅ PostgreSQL (Neon) |
| Signature security | ✅ Replay protection |
| Error handling | ✅ Structured logging |
| Rate limiting | ✅ Implemented |
| Environment validation | ✅ Startup checks |
| On-chain verification | ✅ Transaction receipts |

**Remaining for full production:**
- Migrate signer key to KMS/HSM
- Add RPC failover
- Complete 7-day test cycle

---

## Contact & Resources

- **First Citizen**: `0x2163445A67aF943f7A01B08c770767BbbD4A0Dce`
- **KCP PolygonScan**: https://polygonscan.com/token/0xe51fbe3de28c0a6f5c3154bcfbe92afc53b38787
- **KDR PolygonScan**: https://polygonscan.com/token/0xcb7391773c4f030977dace82e70648bb75db133a
