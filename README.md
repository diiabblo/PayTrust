# PayTrust

**Reputation-Weighted Payroll Protocol**

PayTrust is a decentralized payroll system where salary multipliers fluctuate based on on-chain reputation scores. Built on Stellar Soroban.

## The Concept

Traditional payroll is static - everyone gets the same salary regardless of performance. PayTrust introduces dynamic compensation where:

- Employees with higher reputation scores unlock higher pay rates
- Reputation is derived from GitHub commits, DAO participation, and peer attestations
- Creates a self-reinforcing meritocracy where contribution directly impacts earnings

## Key Features

- **Reputation Contract**: Tracks on-chain reputation scores and attestations
- **Payroll Contract**: Dynamic salary streaming with reputation-based multipliers
- **Governance Contract**: Reputation-weighted voting for slashing and attester management
- **Treasury Contract**: Multi-sig vault with reputation-based access control

## Multiplier Brackets

| Reputation Range | Multiplier |
|-----------------|------------|
| 100-200 | 1.0x |
| 200-300 | 1.2x |
| 300-400 | 1.5x |
| 400+ | 2.0x |

## Project Structure

```
PayTrust/
├── contracts/          # Soroban smart contracts
├── frontend/           # Next.js dashboard
├── backend/            # Event indexer and API
├── docs/               # Issue trackers and guides
└── scripts/            # Deployment scripts
```

## Getting Started

See [docs/ISSUES-CONTRACT.md](docs/ISSUES-CONTRACT.md) for smart contract issues.
See [docs/ISSUES-FRONTEND.md](docs/ISSUES-FRONTEND.md) for frontend issues.
See [docs/ISSUES-TESTING.md](docs/ISSUES-TESTING.md) for testing issues.
See [docs/ISSUES-BACKEND.md](docs/ISSUES-BACKEND.md) for backend issues.

## License

MIT
