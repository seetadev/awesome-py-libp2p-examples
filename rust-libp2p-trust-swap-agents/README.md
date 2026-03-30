# Trust-Aware Swap Agents (rust-libp2p Reference)

A **cross-language reference** showing how trust-aware networking concepts from py-libp2p examples are implemented in a production Rust system coordinating Uniswap V4 swaps on Sepolia.

**Main repository:** [github.com/Patrick-Ehimen/libp2p-v4-swap-agents](https://github.com/Patrick-Ehimen/libp2p-v4-swap-agents)
**Language:** Rust (rust-libp2p 0.54)

> This directory provides a conceptual companion for py-libp2p developers. The full Rust source lives in the main repository.

## Why a Rust Reference in a py-libp2p Collection?

libp2p is language-agnostic at the protocol level. Gossipsub, mDNS, and peer scoring work identically across implementations. This reference shows py-libp2p developers how the same patterns they use in Python scale in a Rust implementation, and serves as a blueprint for py-libp2p ports.

## Concept Mapping: py-libp2p -> rust-libp2p

| Concept | py-libp2p (this repo's examples) | rust-libp2p (this project) |
|---------|----------------------------------|---------------------------|
| Gossipsub messaging | `chat-reputation`: 1 topic, text chat | 2 topics: `v4-swap-agents` + `v4-swap-intents` |
| Peer reputation | `chat-reputation`: 0-100 score, spam penalty | Composite 4-factor score (0.0-1.0): swap count, identity, follow-through, recency |
| Peer scoring | `chat-reputation`: behaviour penalty | P4 (invalid msg, -10), P5 (app score), P7 (behaviour, -1) |
| Identity binding | `eth-off-chain-discovery`: ETH + DHT | EIP-191 personal_sign: PeerId <-> EOA |
| On-chain interaction | `eth-off-chain-discovery`: service registry | Uniswap V4 hook swaps + dynamic fee rebates |
| Coordination | N/A | Propose/Accept/Execute protocol with trust gates |
| Conditional execution | N/A | Reputation-gated swaps (`cswap --min-rep`) |
| Archival | N/A | Filecoin via Synapse SDK sidecar |

## Features

- **Identity Binding** -- EIP-191 signatures link libp2p PeerId to Ethereum address
- **Composite Reputation** -- 4-factor weighted scoring with misbehavior penalties
- **Gossipsub Peer Scoring** -- P4/P5/P7 parameters feed trust into network layer
- **Conditional Swaps** -- Reputation-gated execution with price bounds
- **Coordinated Swaps** -- Multi-agent propose/accept/execute protocol
- **3 Execution Modes** -- Live Sepolia, local Anvil fork, simulation
- **Filecoin Archival** -- Immutable swap log storage via Synapse SDK

## Quick Start

```bash
# Prerequisites: Rust 1.75+
git clone https://github.com/Patrick-Ehimen/libp2p-v4-swap-agents
cd libp2p-v4-swap-agents/agent

# Two terminals, simulation mode (no .env needed):
# Terminal 1:
cargo run -- --simulate

# Terminal 2 (use port from Terminal 1):
cargo run -- --simulate /ip4/127.0.0.1/tcp/<PORT>

# Try these commands:
#   who                              -- Show PeerId + EOA
#   swap 1                           -- Execute swap
#   reputation                       -- Check scores
#   propose 1 a2b 1 b2a --min-rep 0.0  -- Coordinated swap
```

## Test Coverage

109 Rust tests + 10 Solidity tests:

| Module | Tests |
|--------|-------|
| Reputation (scoring, penalties, trust) | 34 |
| Network (gossipsub, P4/P5/P7) | 18 |
| Uniswap (pool keys, V1/V2) | 24 |
| Coordination (proposals, lifecycle) | 10 |
| Simulation (modes, tx hashes) | 9 |
| Archival (log entries, buffer) | 8 |
| Identity (EIP-191, registry) | 6 |
| Solidity (AgentCounter V1 + V2) | 10 |

## Demo Videos

- **Full project demo (4 min):** [youtu.be/3olYjewulnw](https://youtu.be/3olYjewulnw)
- **Cycle 3 -- Trust & Coordination (2 min):** [youtu.be/eU90uIPyoCE](https://youtu.be/eU90uIPyoCE)

## Related Examples in This Repo

- `chat-reputation/` -- py-libp2p gossipsub with peer scoring (simpler version of our reputation system)
- `eth-off-chain-discovery/` -- py-libp2p + Ethereum contract integration (similar identity binding concept)

## License

MIT
