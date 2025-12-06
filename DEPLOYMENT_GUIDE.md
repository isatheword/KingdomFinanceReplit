# 🚀 Kingdom Finance - Production Deployment Guide

## Overview
Complete step-by-step guide to launch Kingdom Finance with KDR minting and KCP citizenship system.

---

## ✅ Pre-Deployment Checklist

### What's Already Built:
- ✅ Full-stack application (React + Express + PostgreSQL)
- ✅ Wallet connection (MetaMask/WalletConnect via RainbowKit)
- ✅ NFT verification system (checks KCP ownership)
- ✅ KDR minting backend with pool division (50k KDR ÷ active citizens)
- ✅ Streak tracking & milestone rewards
- ✅ Admin panel for KCP minting
- ✅ Asset tokenization vault

### What You Need to Deploy:
1. KDR V2 Smart Contract (upgrade from V1)
2. Minting Wallet (backend wallet with minting authority)
3. Environment Secrets Configuration

---

## 📝 STEP 1: Deploy KDR V2 Contract (15 minutes)

### A. Prepare the Contract

The V2 contract is ready at: `contracts/KhalifateDinarV2.sol`

**Key Features:**
- 55% of supply locked in citizen vault (55M KDR)
- `claimForCitizen()` function for backend minting
- Built-in caps: 2.5% single claim, 10% lifetime
- Pause/unpause, emergency recovery
- 7-day upgrade timelock

### B. Deploy via Remix

1. **Open Remix**: https://remix.ethereum.org

2. **Create new file**: `KhalifateDinarV2.sol`

3. **Copy the full contract** from the file ChatGPT gave you

4. **Compile**:
   - Compiler: `0.8.28`
   - Optimization: Enabled (200 runs)

5. **Deploy as UUPS Upgrade**:
   - Connect MetaMask to **Polygon Mainnet**
   - Your existing proxy: `0xcb7391773c4f030977dace82e70648bb75db133a`
   - Call the upgrade function from your deployer wallet
   
6. **Verify Upgrade**:
   ```javascript
   // Check new version deployed
   await contract.version() // Should show V2
   ```

### C. Initialize V2 (if needed)

If this is first deployment, call `initialize()` with:
- `initialOwner`: Your admin wallet
- `treasuryWallet`: Treasury address (25%)
- `governanceWallet`: Governance address (10%)
- `developersWallet`: Developers address (5%)
- `liquidityWallet`: Liquidity address (5%)
- `baytAlMalWallet`: Charity address

---

## 📝 STEP 2: Deploy KCP Smart Contract (15 minutes)

### CRITICAL: Current Proxy Has Wrong Implementation!

The deployed proxy at `0x7d5711ca27757099aa7254faa50b58e771994bdb` has an **OUTDATED** implementation. 
You MUST redeploy the new implementation and upgrade the proxy.

### A. Deploy KCP Implementation Contract

1. **Open Remix IDE**: https://remix.ethereum.org

2. **Create new file**: `KingdomCitizenPassFinal.sol`

3. **Paste the contract code** from `attached_assets/Pasted--SPDX-License-Identifier-MIT-pragma-solidity-0-8-28-OpenZeppelin-Upgradeable-imports-RE-1763412086704_1763412086707.txt`

4. **Compile**:
   - Solidity version: `0.8.28`
   - Enable optimization: `200 runs`

5. **Deploy Implementation**:
   - Select "Injected Provider - MetaMask"
   - Connect to **Polygon Mainnet** (Chain ID: 137)
   - Deploy `KingdomCitizenPassFinal` (NO constructor params)
   - **Save implementation address**: `0x...` ← COPY THIS!

### B. Upgrade the Proxy

**Your existing proxy**: `0x7d5711ca27757099aa7254faa50b58e771994bdb`

1. **In Remix**, load the proxy at address:
   - At Address: `0x7d5711ca27757099aa7254faa50b58e771994bdb`
   - Use `KingdomCitizenPassFinal` ABI

2. **Call `upgradeTo(newImplementation)`**:
   ```
   newImplementation: <IMPLEMENTATION_ADDRESS_FROM_STEP_A>
   ```

3. **Verify the upgrade**:
   - Call `signer()` → should return: `0x0A1B65Ea3c5aB51b280Be7EBE8dd70aF465Cb1A7`
   - Call `name()` → should return: "Kingdom Citizen Pass"
   - Call `totalSupply()` → should work without errors

### C. Verify on Polygonscan

1. **Verify Implementation**:
   - Go to: https://polygonscan.com/address/<NEW_IMPLEMENTATION>#code
   - Click "Verify and Publish"
   - Compiler: `v0.8.28`
   - Optimization: Yes, 200 runs
   - Paste flattened source (or use Remix's verification plugin)

2. **Verify Proxy Points to New Implementation**:
   - Go to: https://polygonscan.com/address/0x7d5711ca27757099aa7254faa50b58e771994bdb#readProxyContract
   - Check that implementation address matches your new deployment

### D. Update Application Config

Update `shared/blockchain.ts` with new implementation address (proxy stays the same):

```typescript
export const CONTRACT_ADDRESSES = {
  KDR: '0xcb7391773c4f030977dace82e70648bb75db133a',
  KCP: '0x7d5711ca27757099aa7254faa50b58e771994bdb',  // Proxy (unchanged)
  KCP_IMPLEMENTATION: '<YOUR_NEW_IMPLEMENTATION_ADDRESS>',  // ← ADD THIS!
  MINTING_ENGINE: '0x01fCbAF9C21848EbC135fA56735BF2Fd01964DbC',
} as const;
```

### E. Test the KCP Contract

1. **Connect wallet** to your app
2. **Go to** `/minting` page
3. **Click** "Claim Citizenship"
4. **Verify**:
   - Backend generates signature successfully (check logs)
   - Transaction executes without revert
   - NFT appears in wallet (check on OpenSea or Polygonscan)
   - PolygonScan shows "CitizenMinted" event
   - `totalSupply()` increments by 1

### Expected Costs

- Implementation deploy: ~0.02 MATIC
- Upgrade proxy: ~0.005 MATIC
- First mint (user pays): ~0.015 MATIC
- **Total (owner): ~0.025 MATIC**

---

## 📝 STEP 3: Set Up Minting Wallet (5 minutes)

### A. Create Dedicated Minting Wallet

1. **Open MetaMask** → Create new account
2. **Name it**: "KDR Minting Engine"
3. **Fund it**: Send ~1 MATIC for gas fees
4. **Export private key**: 
   - Click account → Account details → Export private key
   - **Save securely** (you'll add to Replit Secrets)

### B. Authorize the Minting Wallet

After V2 is deployed, call this function from your **owner wallet**:

```solidity
setCitizenMintingEngine(BACKEND_WALLET_ADDRESS)
```

Replace `BACKEND_WALLET_ADDRESS` with the address from Step 2A.

**To get the address:**
```javascript
// In MetaMask, copy the wallet address
// It looks like: 0x1234...5678
```

---

## 📝 STEP 3: Configure Replit Secrets (2 minutes)

### A. Add Required Secrets

In Replit, go to **Tools** → **Secrets** and add:

#### 1. Minting Wallet Private Key
```
Key: MINTING_WALLET_PRIVATE_KEY
Value: 0xabc123... (from Step 2A)
```

#### 2. Admin API Key (for KCP minting)
```
Key: ADMIN_API_KEY
Value: kingdom-admin-2024-your-secure-key-here
```

#### 3. Polygon RPC URL (optional but recommended)
```
Key: POLYGON_RPC_URL
Value: https://polygon-mainnet.g.alchemy.com/v2/YOUR_KEY
```

Get free Alchemy key: https://www.alchemy.com/

### B. Verify Secrets

Secrets should already exist (created automatically):
- ✅ `DATABASE_URL` (PostgreSQL connection)
- ✅ `VITE_WALLETCONNECT_PROJECT_ID` (already set: 086c2e37...)

---

## 📝 STEP 4: Configure KDR Minting Wallet (5 minutes)

After deploying both KDR and KCP contracts, configure the minting wallet to enable daily KDR claims.

See "STEP 3" above for detailed instructions.

---

## 📝 STEP 5: Test the Complete Flow (10 minutes)

### A. Test Citizenship Request Flow

1. **Open your app**: https://your-replit-url.repl.co
2. **Go to** `/minting` page
3. **Connect wallet** (one WITHOUT KCP NFT)
4. **You should see**: "Claim Your Citizenship" screen with benefits listed
5. **Click**: "Request Citizenship Pass"

### B. Test Admin KCP Minting

1. **Go to** `/admin` page
2. **Enter wallet address** from Step 4A
3. **Click**: "Mint Citizenship Pass"
4. **Verify**: User receives KCP NFT

### C. Test KDR Minting

1. **User refreshes** `/minting` page
2. **Should see**: "Verified Kingdom Citizen" badge
3. **Click**: "Claim Daily Reward"
4. **Verify**: KDR tokens appear in wallet

---

## 📝 STEP 6: Launch Checklist ✅

Before going live, verify:

- [ ] KDR V2 contract deployed and verified on Polygonscan
- [ ] `setCitizenMintingEngine()` called successfully
- [ ] Minting wallet has MATIC for gas
- [ ] All Replit Secrets configured
- [ ] Test wallet successfully minted KDR
- [ ] Admin panel works for KCP minting
- [ ] Database connected and migrations run
- [ ] App published and accessible

---

## 🎯 User Flow (Production)

### For New Citizens:

1. **Visit**: https://your-app.repl.app
2. **Connect Wallet**: Click "Connect Wallet" in header
3. **Request Citizenship**: 
   - Go to "Mint" tab
   - Click "Request Citizenship Pass"
   - Contact support via Telegram
4. **Admin Approves**: You mint KCP NFT for them
5. **Start Minting**: 
   - User refreshes page
   - Click "Claim Daily Reward"
   - Receives KDR from shared pool (50k ÷ active citizens)

### Pool Division Model:

- **Daily Pool**: 50,000 KDR (Year 1-2), halves every 2 years
- **Base Reward**: dailyPool ÷ activeCitizens
- **Streak Bonus**: +1% per consecutive day (max 100%)
- **Milestones**: 
  - 7 days: +5 KDR
  - 30 days: +15 KDR
  - 90 days: +50 KDR
  - 365 days: +150 KDR

---

## 🔒 Security Notes

### Smart Contract Safety:
- ✅ Lifetime cap: 10% of supply per citizen
- ✅ Single claim cap: 2.5% of supply
- ✅ ReentrancyGuard on all functions
- ✅ Pausable in case of emergency
- ✅ 7-day timelock on upgrades

### Backend Safety:
- ✅ NFT verification before every mint
- ✅ One mint per day check (database-backed)
- ✅ Private key stored in Replit Secrets
- ✅ Admin endpoints protected by API key

---

## 🐛 Troubleshooting

### "Minting wallet not initialized"
- Check `MINTING_WALLET_PRIVATE_KEY` in Secrets
- Restart the workflow

### "Not citizen engine"
- Verify `setCitizenMintingEngine()` was called
- Check minting wallet address matches

### "Already minted today"
- This is correct! Come back tomorrow
- Users can only mint once per 24 hours

### "Exceeds single claim cap"
- Contact is trying to claim > 2.5% of supply
- This is a safety feature working correctly

---

## 📞 Support

If you encounter issues:
1. Check Replit logs
2. Verify all secrets are set
3. Check Polygonscan for transaction status
4. Contact Replit support if needed

---

## 🎉 Congratulations!

Once all steps are complete, Kingdom Finance is **LIVE**! 

Users can:
- ✅ Connect wallets
- ✅ Request citizenship
- ✅ Mint KDR daily from shared pool
- ✅ Build streaks for bonuses
- ✅ Earn milestone rewards

---

**Built with** ❤️ **by Replit Agent**
