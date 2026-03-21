# P2P Agent Payment Coordination with py-libp2p

A demo where AI agents negotiate and complete payments peer-to-peer using
[py-libp2p](https://github.com/libp2p/py-libp2p), inspired by Google's
[Agent-to-Agent Payments (AP2)](https://github.com/anthropics/ap2) protocol.

Buyers broadcast purchase intents over GossipSub. Competing merchants respond
with cart offers via direct libp2p streams. The buyer selects the best offer,
sends payment, and receives escrow confirmation followed by a final receipt --
all without a central server.

## Concepts Demonstrated

- **GossipSub** -- publish/subscribe mesh for intent broadcasting and peer announcements
- **Bootstrap discovery** -- well-known node that maintains a peer registry
- **Direct streams** -- point-to-point libp2p streams for cart offers, payments, and receipts
- **Custom protocol handlers** -- `/ap2-sim/1.0.0` protocol with length-prefix framing
- **Escrow** -- simulated hold/release/refund lifecycle with expiry detection

## Architecture

| Node | Role |
|------|------|
| **Bootstrap Node** | Peer discovery, mesh summary broadcasts |
| **Merchant Agent(s)** | Listen for intents, send cart offers, process payments, manage escrow |
| **Buyer Agent** | Publish intent, collect offers, select best, pay, receive receipt |

### Flow

```
Buyer --[intent]--> GossipSub --[heard by]--> Merchants
Merchants --[cart offer]--> Buyer (direct stream)
Buyer --[payment]--> Selected Merchant (direct stream)
Merchant --[escrow hold]--> Buyer
Merchant --[escrow release]--> Buyer
Merchant --[receipt]--> Buyer
```

## Prerequisites

- Python 3.10+
- pip

## Setup

```bash
pip install -r requirements.txt
```

## Usage

### Quick Start (single command)

```bash
python quick_start.py
```

This launches a bootstrap node, two merchants, and a buyer in subprocesses and
runs the full negotiation flow automatically.

### Manual (4 terminals)

**Terminal 1 -- Bootstrap node:**

```bash
python bootstrap_node.py --port 8000
```

Copy the multiaddr printed to stdout (e.g. `/ip4/127.0.0.1/tcp/8000/p2p/Qm...`).

**Terminal 2 -- Merchant A:**

```bash
python merchant_agent.py --port 8001 --name "QuickShoot Studios" --price 350 \
    --bootstrap /ip4/127.0.0.1/tcp/8000/p2p/Qm...
```

**Terminal 3 -- Merchant B:**

```bash
python merchant_agent.py --port 8002 --name "Premium Films" --price 450 \
    --bootstrap /ip4/127.0.0.1/tcp/8000/p2p/Qm...
```

**Terminal 4 -- Buyer:**

```bash
python buyer_agent.py --port 8003 --budget 400 \
    --description "Book a videographer for an event" \
    --bootstrap /ip4/127.0.0.1/tcp/8000/p2p/Qm...
```

The buyer will collect offers for 5 seconds, pick the cheapest one within
budget, pay, and print the receipt.

### Integration Tests

```bash
python integration_test.py
```

## File Descriptions

| File | Purpose |
|------|---------|
| `protocol.py` | Shared message types (Pydantic), protocol constants, length-prefix framing |
| `payment.py` | Mock payment verifier, escrow manager, simulated service delivery |
| `bootstrap_node.py` | Peer discovery node with GossipSub mesh summary broadcasts |
| `merchant_agent.py` | Merchant that responds to intents with cart offers and handles payments |
| `buyer_agent.py` | Buyer that publishes intents, selects best offer, and completes payment |
| `quick_start.py` | One-command launcher that spins up the full demo |
| `integration_test.py` | E2E tests for the payment stream flow, escrow lifecycle, and offer selection |

## py-libp2p Features Used

| Feature | How it is used |
|---------|---------------|
| `new_host` | Create libp2p hosts for each agent |
| GossipSub | Broadcast buyer intents and agent announcements on the `ap2-marketplace` topic |
| Pubsub `subscribe` / `publish` | Subscribe to topic, publish intents and announces |
| `set_stream_handler` | Register `/ap2-sim/1.0.0` handler for incoming cart offers and payments |
| `new_stream` | Open direct streams to peers for offers, payments, and rejections |
| Mplex muxer | Multiplex multiple streams over a single connection |
| `info_from_p2p_addr` | Parse multiaddr strings into peer info for `host.connect` |
| Length-prefix framing | 4-byte big-endian header over raw libp2p streams |

## Inspired By

- [AP2 -- Agent Payments Protocol](https://github.com/anthropics/ap2)
- [a2a-x402 -- Agent-to-Agent with x402 payments](https://github.com/anthropics/a2a-x402)
- [P2P Federated Learning with libp2p](https://github.com/libp2p/go-libp2p/tree/master/examples)
- [Filecoin agent-based storage deals](https://spec.filecoin.io/)
