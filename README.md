# NovaChain (NOVA)

High-Performance Layer 1 Blockchain Built for Web3 Gaming.

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-v0.1.0-orange)
![Status](https://img.shields.io/badge/network-testnet-yellow)

---

## Overview

NovaChain adalah Layer 1 blockchain yang dirancang khusus untuk industri Web3 Gaming.  
Berbeda dengan blockchain general-purpose seperti Ethereum, NovaChain mengoptimalkan arsitekturnya untuk:

- High-frequency micro-transactions
- NFT in-game assets
- Esports reward systems
- Real-time game interaction

Tujuan utama NovaChain adalah menciptakan infrastruktur blockchain yang cepat, murah, dan scalable untuk generasi game Web3 berikutnya.

---

## Key Features

- 15,000+ Transactions Per Second
- 1.5s Block Time
- Deterministic Finality (~2s)
- EVM-Compatible (NovaVM)
- Native NFT Engine
- Delegated Proof of Stake (DPoS)
- On-chain Governance
- Built-in Staking Module

---

## Architecture Overview

NovaChain menggunakan arsitektur modular yang terdiri dari:

Consensus Layer:
- Delegated Proof of Stake (DPoS)
- Validator-based security model
- Slashing mechanism

Execution Layer:
- NovaVM (EVM-compatible)
- Solidity smart contract support

Networking Layer:
- P2P node communication
- JSON-RPC server

Application Layer:
- Gaming SDK (Unity & Unreal ready)
- NFT engine
- Governance contract

---

## Project Structure

```
novachain-core/
│
├── cmd/
│   └── novachaind/
│
├── consensus/
│   └── dpos/
│
├── core/
│   ├── block.go
│   ├── transaction.go
│   ├── mempool.go
│   └── state_transition.go
│
├── vm/
│   └── novavm/
│
├── rpc/
│
├── contracts/
│   ├── staking.sol
│   ├── governance.sol
│   └── nft_engine.sol
│
├── sdk/
│   ├── js-sdk/
│   └── unity-sdk/
│
├── config/
│   └── genesis.json
│
├── docs/
│
├── go.mod
├── Makefile
└── README.md
```

---

## Installation

### Requirements

- Go 1.22+
- Make
- Docker (optional)

---

### Clone Repository

```
git clone https://github.com/novachain/novachain-core.git
cd novachain-core
```

---

### Build Binary

```
make build
```

Binary akan tersedia di:

```
build/novachaind
```

---

## Run Local Testnet

### Initialize Node

```
make init
```

### Start Node

```
make start
```

Default RPC endpoint:

```
http://localhost:8545
```

---

## RPC Example

Check latest block:

```
curl -X POST http://localhost:8545 \
-H "Content-Type: application/json" \
-d '{"jsonrpc":"2.0","method":"nova_blockNumber","params":[],"id":1}'
```

---

## Running a Validator Node

### Minimum Staking Requirement

```
100,000 NOVA
```

### Start Validator

```
novachaind start --validator
```

Validator rewards didistribusikan per block dan subject to slashing jika terjadi malicious behavior.

---

## Tokenomics

Token Name: NovaChain  
Symbol: NOVA  
Total Supply: 1,000,000,000 NOVA  

### Allocation

- 30% Ecosystem & Gaming Rewards
- 20% Staking Rewards
- 15% Team (3-4 year vesting)
- 15% Investors
- 10% Marketing
- 10% Liquidity

### Utility

- Gas fees
- Validator staking
- Governance voting
- NFT minting
- Tournament rewards

---

## Governance

NovaChain mengimplementasikan on-chain governance system.

Holders dapat:

- Submit proposal
- Vote on protocol upgrades
- Vote on treasury allocation
- Adjust network parameters

Voting power berdasarkan jumlah NOVA yang di-stake.

---

## Security

- Slashing mechanism
- Rate-limited RPC
- Multi-signature treasury
- Audit-ready smart contracts
- Deterministic finality

Security audit akan dilakukan sebelum mainnet launch.

---

## Roadmap

2026
- Testnet Launch
- 5 Indie Game Partnerships
- Community Airdrop

2027
- Mainnet Launch
- NFT Marketplace
- 50+ Games Integrated

2028
- Web3 Esports Platform
- 1M Active Users

---

## Contributing

Pull requests are welcome.

For major changes, please open an issue first to discuss what you would like to change.

---

## License

MIT License

---

## Disclaimer

NovaChain masih dalam tahap pengembangan (Testnet Phase).  
This repository is experimental and not production-ready.
