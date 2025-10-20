# Sparrow Finance

**Multi-Chain Liquid Staking Protocol**

[![Website](https://img.shields.io/badge/Website-sparrowfinance.xyz-blue)](https://sparrowfinance.xyz)
[![App](https://img.shields.io/badge/App-app.sparrowfinance.xyz-green)](https://app.sparrowfinance.xyz)
[![Docs](https://img.shields.io/badge/Docs-docs.sparrowfinance.xyz-orange)](https://docs.sparrowfinance.xyz)
[![Twitter](https://img.shields.io/badge/Twitter-@SPROFinance-1DA1F2)](https://x.com/SPROFinance)

---

## Overview

Sparrow Finance is a **multi-chain liquid staking protocol** that enables users to stake native blockchain assets (AVAX, BEAM, SOL, STRK, BTC) while maintaining full liquidity through tokenized staking positions.

**Developed by:** [Cypher Networks, LLC](https://cyphernetworks.xyz) (Florida, USA)  
**Governance:** Sparrow Foundation (Cayman Islands, DAO-controlled)

---

## 🚀 Live Deployments **Active Testnets:**

| Chain | Network | Status | Token |
|-------|---------|--------|-------|
| **Avalanche** | Fuji Testnet | ✅ Live | spAVAX |
| **Beam** | Beam Testnet | ✅ Live | spBEAM |
| **Solana** | Solana Testnet | ✅ Live | spSOL |
| **Starknet** | Sepolia Testnet | 🔜 Coming Soon | spSTRK, spBTC |

### **Try It Now:**
- **Staking Interface:** [app.sparrowfinance.xyz](https://app.sparrowfinance.xyz)
- **Swap Router:** Active on Avalanche & Beam testnets (0.3% fee)

---

## 💡 The Problem

Traditional staking creates friction:

- ❌ **Technical Complexity:** Manual validator selection, reward claiming, and delegation management
- ❌ **Illiquidity:** Assets locked for 14-21 days during unbonding
- ❌ **Opportunity Cost:** Cannot participate in DeFi while staking
- ❌ **Manual Management:** Users must track rewards and re-stake manually

---

## ✅ The Solution

Sparrow Finance abstracts complexity and restores liquidity:

- ✅ **One-Click Staking:** No validator setup or technical knowledge required
- ✅ **Instant Liquidity:** Trade spTokens on DEXs anytime (no 21-day lock)
- ✅ **Auto-Compounding:** Rewards automatically increase token value
- ✅ **DeFi-Ready:** Use spTokens as collateral, in lending, or yield strategies
- ✅ **Multi-Chain:** Single protocol across EVM and non-EVM chains

---

## 🏗️ Technical Architecture

### **Multi-Chain, Multi-Language Implementation**

```
┌─────────────────────────────────────────────────────────┐
│                   User Interface                         │
│         (Web App, Mobile, DeFi Integrations)            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              Smart Contract Layer                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ spAVAX   │  │ spBEAM   │  │ spSOL    │  │ spSTRK │ │
│  │ (EVM)    │  │ (EVM)    │  │ (Solana) │  │ (Cairo)│ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│           Validator Integration Layer                    │
│     Native staking contracts on each blockchain         │
└─────────────────────────────────────────────────────────┘
```

### **Technology Stack**

**EVM Chains (Solidity 0.8.25):**
- UUPS Upgradeable Proxy Pattern
- OpenZeppelin Security Libraries v5.0+
- Validator auto-staking and reserve management
- Multi-token reward claiming and swapping

**Solana (Rust/Anchor):**
- Native Solana program architecture
- SPL Token standard
- Program Derived Addresses (PDAs)
- Epoch-based reward distribution

**Starknet (Cairo) - Coming Soon:**
- Native Cairo implementation
- Support for STRK and wrapped BTC
- Layer-2 scalability benefits

### **Core Features**

**Liquid Staking Mechanism:**
```
User stakes 100 AVAX
    ↓
Receives 100 spAVAX (1:1 initial rate)
    ↓
Protocol stakes to validators
    ↓
Earns 10 AVAX rewards (10% APY)
    ↓
Protocol fee: 0.8 AVAX (8%)
User rewards: 9.2 AVAX (92%)
    ↓
Exchange rate increases: 1.092 AVAX per spAVAX
    ↓
User's 100 spAVAX now worth 109.2 AVAX
```

**Key Innovations:**
- **Reserve Management:** 10% liquid reserves for instant small withdrawals
- **Auto-Staking:** Automatically delegates excess reserves to validators
- **Multi-Token Rewards:** Claims and converts ecosystem tokens (WBEAM, ATH, etc.)
- **Upgradeable:** UUPS pattern enables rapid feature deployment
- **Cross-Chain:** Unified UX across different blockchain architectures

---

## 💰 Economic Model

### **Fee Structure**

```
Protocol Fee: 8% of staking rewards
├─ Sparrow Foundation (DAO): 5%
└─ Development Fund: 3%

User Retention: 92% of all staking rewards
```

*The DAO may adjust fees up to a 10% cap to maintain competitiveness.*

### **DAO Revenue Model**

**Staking Fees:**
- 8% of all validator rewards across all chains
- Recurring, predictable revenue stream
- Scales linearly with Total Value Locked (TVL)

**Swap Fees:**
- 0.3% fee on Sparrow Swap router
- Active on Avalanche and Beam testnets
- Additional revenue stream for treasury

### **SPRO Governance Token (Proposed)**

The SPRO token will enable DAO governance over:
- Protocol fee adjustments
- Validator selection and parameters
- Treasury management and allocations
- Development fund priorities
- Future chain integrations

```

**Sparrow's Advantage:**
- ✅ True multi-chain (EVM + Solana + Starknet)
- ✅ Multi-language capability (Solidity + Rust + Cairo)
- ✅ First mover on Beam
- ✅ Advanced features (auto-staking, reserves, multi-token rewards)
- ✅ Proven execution (3 chains live on testnet)

---
Supported Chains:       6+ (AVAX, BEAM, SOL, STRK, BTC, + more)
```

---

## 🔐 Security

### **Current Measures**

**Smart Contract Security:**
- ✅ OpenZeppelin audited libraries (EVM)
- ✅ Anchor framework (Solana)
- ✅ ReentrancyGuard protection
- ✅ UUPS upgradeable pattern
- ✅ Access control mechanisms
- ✅ Emergency pause functions
- ✅ Comprehensive test coverage (>90%)

**Testing & Analysis:**
- ✅ Mythril static analysis
- ✅ Slither vulnerability scanning
- ✅ 35+ unit tests (100% passing)
- ✅ Testnet battle-tested

---

## 📚 Documentation

- **Website:** [sparrowfinance.xyz](https://sparrowfinance.xyz)
- **App:** [app.sparrowfinance.xyz](https://app.sparrowfinance.xyz)
- **Documentation:** [docs.sparrowfinance.xyz](https://docs.sparrowfinance.xyz)
- **GitHub:** [github.com/Sparrow-Finance](https://github.com/Sparrow-Finance)
- **Twitter:** [@SPROFinance](https://x.com/SPROFinance)

---

## 🤝 Get Involved

### **For Investors:**

- Contact: info@sparrowfinance.xyz

### **For Users:**
- Try the [testnet app](https://sparrowfinance.xyz)
- Follow us on [Twitter](https://x.com/SPROFinance)

---

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| Website | [sparrowfinance.xyz](https://sparrowfinance.xyz) |
| App | [app.sparrowfinance.xyz](https://app.sparrowfinance.xyz) |
| Docs | [docs.sparrowfinance.xyz](https://docs.sparrowfinance.xyz) |
| Twitter | [@SPROFinance](https://x.com/SPROFinance) |
| GitHub | [github.com/Sparrow-Finance](https://github.com/Sparrow-Finance) |

---

##  Contact

**Business Inquiries:** team@sparrowfinance.xyz  
**Investment Inquiries:** investors@sparrowfinance.xyz  
**Technical Support:** support@sparrowfinance.xyz

---

Built with ❤️ by Cypher Networks, LLC

*Empowering users to stake without sacrifice.*
