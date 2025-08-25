# GWei Flow

A dynamic NFT generation and trading platform powered by generative algorithms on the Stacks blockchain. The platform creates unique, on-chain parameterized digital assets with verifiable characteristics and built-in creator economics.

## Overview

GWei Flow enables users to:
- Generate unique digital assets with algorithmic complexity
- Mint NFTs with provable on-chain generation parameters
- Trade NFTs with transparent royalty mechanisms
- Verify the uniqueness of each digital artifact

The system leverages on-chain parameter storage and off-chain metadata to create a flexible, gas-efficient NFT ecosystem that empowers creators and collectors.

## Architecture

The smart contract system implements the SIP-009 NFT standard with advanced generative and marketplace functionality.

```mermaid
graph TD
    A[Creator/Collector] -->|Mint NFT| B[Flow Mint Contract]
    B -->|Store Parameters| C[On-Chain Registry]
    B -->|Generate Unique Hash| D[Pattern Verification]
    B -->|Link Metadata| E[Decentralized Storage]
    A -->|Trade NFT| F[Dynamic Marketplace]
    F -->|Royalties| G[Original Creator]
    F -->|Payment| H[Seller]
```

## Contract Documentation

### Flow Mint Contract

Core contract managing NFT generation, ownership, and marketplace interactions.

#### Key Features
- Algorithmic parameter storage and verification
- Automated creator royalty distribution
- Flexible marketplace functionality
- Cryptographic uniqueness validation

#### Access Control
- Minting: Open participation model
- Trading: Owner-restricted transactions
- Admin Functions: Controlled contract management

## Getting Started

### Prerequisites
- Clarinet development environment
- Stacks wallet
- STX tokens for minting and trading

### Basic Usage

1. Mint a new Generative NFT:
```clarity
(contract-call? .flow-mint mint-generative
    u12345                     ;; seed
    "hexagonal"               ;; generation-type
    u100                      ;; width
    u100                      ;; height
    u5                        ;; complexity
    "blue"                    ;; primary color
    "red"                     ;; secondary color
    "white"                   ;; background color
    "https://metadata.uri"    ;; metadata URI
)
```

2. List an NFT for sale:
```clarity
(contract-call? .flow-mint list-for-sale
    u1              ;; token-id
    u100000000      ;; price (in STX)
    u1000           ;; expiry block height
)
```

## Development

### Testing
```bash
clarinet test
clarinet check
```

### Local Development
1. Clone repository
2. Install Clarinet
3. Run interactive console: `clarinet console`

## Security Considerations

### Mechanism Design
- Cryptographic parameter uniqueness
- Flexible metadata management
- Transparent royalty calculations

### Best Practices
- Validate generation parameters
- Verify listing integrity
- Confirm ownership before transactions
- Utilize secure, decentralized storage

### Royalty Dynamics
- Creator royalties on secondary markets
- Configurable royalty percentages
- Maximum royalty protection