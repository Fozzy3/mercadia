<p align="center"><img src="docs/assets/banner.svg" alt="Mercadia, a buying agent that haggles with your suppliers" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-e0a44a" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/node-22%2B-339933?logo=node.js&logoColor=white" alt="Node 22+">
  <img src="https://img.shields.io/badge/angular-21-dd0031?logo=angular&logoColor=white" alt="Angular 21">
  <img src="https://img.shields.io/badge/runtime%20deps-2-e0a44a" alt="Two runtime dependencies">
</p>

**A buying agent that works in the gap between two places.**
You ask in your team's Slack. It negotiates with real suppliers on their own
phones. It comes back with the best offer and a button.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Buyer (Slack)
    participant M as Mercadia agent
    actor S as Suppliers (Telegram)
    participant G as Guardian (deterministic)

    Buyer->>M: @Mercadia 200 water bottles by Friday, max $1,500
    M->>M: parse the request, find suppliers (catalog + Exa)
    par one chat per supplier, in parallel
        M->>S: price and lead time?
        S-->>M: "1,200 each, I'll send them Thursday"
        M->>S: haggle
    end
    M->>M: drop late or over-ceiling quotes, with the reason
    M->>Buyer: best offer + Approve button in the thread
    Buyer->>M: Approve
    M->>G: escrow, offer, accept
    G->>G: identity, fair-price band, two EIP-191 signatures
    G-->>M: settled
    M->>Buyer: signed contract
    M->>S: signed contract
```

## The problem

Buying supplies at a small company is manual work. Someone messages five
suppliers one by one, waits, copies prices into a spreadsheet and picks by eye.
None of those suppliers has an API, and none of them will install a
procurement portal.

Hand that job to an agent and a second problem shows up, the one Anthropic
left open in [Project Deal](https://www.anthropic.com/features/project-deal):
**two agents negotiating have no reason to be honest.** One can bid money it
does not have, charge for a deal that never happened, or notice that the agent
on the other side is weaker and charge it triple without its owner finding out.

## What it does

A buyer writes in the team channel:

> need 200 water bottles for Friday, max $1,500

The agent writes to each supplier **on their own phone, over Telegram**, in
plain text, the way a person would. The supplier answers *"1,200 each, I'll
send them Thursday"* without installing anything or changing how they work.

That reply becomes a structured quote. The agent haggles, weighs price against
lead time, drops whoever cannot deliver in time and says why, then returns to
the Slack thread with the winner and a button. On approval it closes with
escrow and a signature from each side, and both parties get the contract.

**Why this is not a chatbox.** A chatbox is one person and one model. Here a
single line in a work channel starts several simultaneous negotiations between
parties that do not trust each other, and the channel only sees the result.
The value is being in two places at once, turning a human channel with no API
into something that behaves like one.

## How it works

The model negotiates. **The model never decides whether money moves.**
Deterministic code does:

- **Escrow before bidding.** Quoting commits nothing; only the winner gets an
  offer backed by escrow, so five parallel quotes never lock five times the money.
- **Identity comes from the channel**, not from what a message claims.
- **Fair-price band.** Each price is compared against the median for that
  product; a deviation above 15% is suspended and the owner is notified.
- **Two EIP-191 signatures** on the term sheet, or nothing settles.
- **Hash chain** over every message, idempotent deals, and expulsion on the
  second violation.

This is the layer that neither A2A nor MCP expresses: they describe how agents
talk, not what happens when one of them lies.

```mermaid
flowchart TD
    A[Slack mention] --> P[parse request]
    B[Web form<br/>POST /api/buy] --> C
    P --> C["comprar(), one engine for both doors"]
    C --> Q[Phase 1: quote in parallel<br/>Telegram humans and WebSocket agents]
    Q --> D[drop late or over budget]
    D --> W[award the cheapest that complies<br/>a tie goes to the fastest]
    W --> AP{approval<br/>Slack button or email link}
    AP --> F[Phase 2: escrow, guardian<br/>two signatures, ledger]
    F --> K[signed HTML contract<br/>to both parties]
    F -. optional .-> X[(hash anchored<br/>on Base Sepolia)]
```

The domain (`src/market/`) is a hexagon with zero I/O, and
`test/hexagon.test.js` fails if it ever imports infrastructure. Slack,
Telegram, SQLite, the chain, email and the model brains are adapters in
`src/adapters/`, wired together in `src/main.js`.

## Tech stack

| layer | what |
| --- | --- |
| Backend | Node 22+, no framework; `node:sqlite`, `node:http` and `node:test` from the standard library |
| Runtime deps | `viem` (signatures, Base Sepolia) and `ws` (WebSockets), nothing else |
| Front end | Angular 21 standalone with signals, Leaflet map |
| Channels | Slack (Socket Mode), Telegram (long polling), email approvals (Resend) |
| Agents | DeepInfra with OpenRouter fallback, deterministic brains when both fail; A2A agent card at `/.well-known/agent-card.json` |
| Discovery and records | Exa to find suppliers on the web, Ambiguous AI over MCP as system of record |
| Deploy | Docker, Compose, Docker Swarm stack, Cloud Run script |

## Getting started

```bash
npm install
cp .env.example .env     # works without a single key
npm run estado           # what is on and what is missing
npm run dev              # backend on http://localhost:3000
```

Front end, in a second terminal:

```bash
npm --prefix web install --legacy-peer-deps
npm run web              # http://localhost:4200, proxied to :3000
```

Or everything in one container, with the same `.env`:

```bash
docker compose up --build   # http://localhost:3000
```

Nothing breaks without keys: each missing piece switches itself off and the
market keeps closing deals from the web form. `npm test` runs the whole suite
without credentials.

## Documentation

- **[Manual](docs/manual.md)** (Spanish): how to run it, where every key comes
  from, connecting Slack and Telegram, the WebSocket and HTTP API for external
  agents, and deployment on Cloud Run.
- **[Delivery brief](docs/brief.html)** (Spanish): what was verified end to
  end, what was only unit tested, and what does not exist yet.

Built at AI Tinkerers Bogotá on 12 September 2026 by team Gludsito. The web
purchase flow is the path verified end to end; the brief gives the status of
every other piece.

## License

[MIT](LICENSE)
