# Security Considerations

## Overview
This document outlines security measures implemented in KingdomFinance and known limitations that should be addressed before production deployment.

## Implemented Security Measures

### 1. Signature Replay Protection (Backend)
**Status**: ✅ Implemented

The backend tracks issued KCP signatures to prevent the server from issuing multiple signatures to the same user:

- Database fields `kcpSignatureIssued` and `kcpSignatureIssuedAt` track signature issuance
- `/api/kcp/sign` endpoint checks if signature was already issued
- Rate limiting: 3 signature requests per 5 minutes per IP
- On-chain verification before signature issuance

**Protection Scope**: Prevents the API from issuing duplicate signatures.

### 2. Transaction Verification
**Status**: ✅ Implemented

The `/api/kcp/confirm` endpoint verifies KCP mint transactions:

- Fetches transaction receipt from blockchain
- Verifies transaction success status
- Checks transaction was sent to correct KCP contract
- Verifies transaction sender matches claimed wallet
- Validates Transfer event from zero address (mint proof)

### 3. Environment Security
**Status**: ✅ Implemented

- Required environment variables validated on startup
- Signer private key loaded from environment (not hardcoded)
- Proper error messages without exposing sensitive data

### 4. Rate Limiting
**Status**: ✅ Implemented

- Signature endpoint: 3 requests per 5 minutes
- General API: 100 requests per minute
- In-memory implementation (single-instance deployment)

### 5. Error Handling
**Status**: ✅ Implemented

- Structured logging with context
- User-friendly error messages (technical details hidden)
- Error tracking for debugging

## Known Limitations & Required Improvements

### 1. On-Chain Signature Replay Vulnerability
**Status**: ⚠️ **CRITICAL** - Requires Smart Contract Upgrade

**Issue**: The current KCP signature scheme signs only `hash(address)`, which creates a permanent, reusable signature. If this signature is intercepted (via network sniffing, leaked logs, or malicious frontend), an attacker can replay it indefinitely to mint unlimited KCP NFTs for that address.

**Current Mitigation**: 
- Backend prevents issuing multiple signatures ✅
- On-chain replay prevention: ❌ NOT IMPLEMENTED

**Required Fix** (Smart Contract Changes):
```solidity
// Add to KCP contract:
mapping(uint256 => bool) public usedNonces;

function drawCitizenSignature(
    address user,
    uint256 nonce,
    bytes memory signature
) external {
    require(!usedNonces[nonce], "Nonce already used");
    require(verify(user, nonce, signature), "Invalid signature");
    
    usedNonces[nonce] = true;
    _mint(user, tokenId);
}
```

**Backend Changes Needed**:
- Include nonce in signature: `hash(address, nonce, expiry)`
- Track nonce per user in database
- Increment nonce after successful mint
- Add signature expiry (e.g., 24 hours)

**Priority**: HIGH - Must be fixed before production launch

### 2. Key Management
**Status**: ⚠️ Needs Improvement

**Current**: Private key loaded from environment variable  
**Recommended**: Use AWS KMS, HashiCorp Vault, or hardware security module (HSM)

**Priority**: MEDIUM - Required for production

### 3. Single Point of Failure (RPC)
**Status**: ⚠️ Needs Improvement

**Current**: Single public RPC endpoint  
**Recommended**: 
- Multiple RPC providers with automatic failover
- Dedicated RPC node subscription (Alchemy, Infura)
- Circuit breaker pattern for RPC failures

**Priority**: MEDIUM - Required for production

### 4. Rate Limiting (Multi-Instance)
**Status**: ⚠️ Limited

**Current**: In-memory rate limiting (single instance only)  
**Recommended**: Redis-based rate limiting for multi-instance deployments

**Priority**: LOW - Only needed if scaling beyond single instance

## Production Checklist

Before launching to production:

- [ ] **CRITICAL**: Implement on-chain nonce-based signature scheme
- [ ] **CRITICAL**: Migrate signer key to secure vault (KMS/HSM)
- [ ] **CRITICAL**: Set up dedicated RPC provider with failover
- [ ] Set up monitoring and alerting (error rates, transaction failures)
- [ ] Implement proper logging infrastructure (log aggregation)
- [ ] Add automated testing (unit, integration, E2E)
- [ ] Set up CI/CD pipeline
- [ ] Configure database backups and recovery procedures
- [ ] Perform security audit of smart contracts
- [ ] Load testing for expected user volume

## Reporting Security Issues

If you discover a security vulnerability, please email security@kingdomfinance.io (do not create public issues).

---
**Last Updated**: November 16, 2025  
**Review Required**: Before Production Deployment
