# ⚡ Kingdom Finance - Quick Start

## 🎯 Launch in 3 Steps

### STEP 1: Deploy KDR V2 Contract
```bash
1. Open Remix: https://remix.ethereum.org
2. Copy contract from: contracts/KhalifateDinarV2.sol
3. Deploy to Polygon Mainnet as UUPS upgrade
4. Call: setCitizenMintingEngine(BACKEND_WALLET_ADDRESS)
```

### STEP 2: Add Secrets to Replit
```bash
Tools → Secrets → Add:

MINTING_WALLET_PRIVATE_KEY=0x... (your backend wallet)
ADMIN_API_KEY=your-secure-key-here
```

### STEP 3: Test & Launch
```bash
1. Go to /minting page
2. Connect wallet without KCP → See citizenship request
3. Go to /admin → Mint KCP for test wallet
4. User refreshes → Can now mint KDR!
```

---

## 🔑 What You Need

### From Contract Deployment:
- [ ] Minting wallet address
- [ ] Minting wallet private key
- [ ] Confirmation that `setCitizenMintingEngine()` was called

### For Replit:
- [ ] `MINTING_WALLET_PRIVATE_KEY` secret
- [ ] `ADMIN_API_KEY` secret

---

## ✅ How to Verify It's Working

### Test Citizenship Request:
1. Connect wallet (without KCP NFT)
2. Go to `/minting`
3. Should see: "Claim Your Citizenship" with benefits

### Test Admin Minting:
1. Go to `/admin`
2. Enter wallet address
3. Click "Mint Citizenship Pass"

### Test KDR Minting:
1. User refreshes `/minting`
2. Should see: "Verified Kingdom Citizen"
3. Click "Claim Daily Reward"
4. Check wallet for KDR tokens

---

## 🎉 Done!

Once you complete these 3 steps, your app is **LIVE**.

Full details: See `DEPLOYMENT_GUIDE.md`
