# ChainPass: blockchain digital passport

A digital passport authority built two ways in one repository:

1. **Browser demo** (`index.html`): a self-contained page that simulates a blockchain in your browser,
   with real SHA-256 hashing and proof-of-work mining. No server, no wallet, no install.
2. **Solidity smart contracts** (`contracts/`): the same idea as real on-chain code, with role-based
   access control, tested with Hardhat.

The two are separate. The demo page does not talk to the contracts.

**Live demo:** [blockchain-based-digital-passport.vercel.app](https://blockchain-based-digital-passport.vercel.app/)
(the browser demo only)

## Browser demo

- **Blockchain engine:** SHA-256 through the Web Crypto API, with proof-of-work mining.
- **Issue passports:** mint a passport with a biometric hash and commit it to the chain.
- **Verify passports:** checks hash integrity, chain links, expiry and revocation.
- **Revoke and transfer:** revocations and inter-agency record transfers are written to the chain as records.
- **Blockchain explorer:** inspect each block's hash, nonce and link to the previous block.
- **MRZ generation:** machine readable zone output for each passport (ICAO 9303 format).
- **Audit log:** timestamped activity trail with JSON export.

To run it locally, open `index.html` in a modern browser. It is deployed as a static site on Vercel
(see `vercel.json`).

## Smart contracts

| Contract | What it does |
| --- | --- |
| `PassportRegistry` | One country's passport authority: issue, renew, suspend, reinstate, revoke and mark lost; multi-signature revocation; border alerts; visas with entry limits; border crossing records; emergency pause. |
| `PassportFactory` | Deploys one `PassportRegistry` per country code and keeps a list of them. |
| `BorderGateway` | A stateless gateway for border kiosks. It checks a traveller's passport status in real time and records the crossing if they are cleared. |

Access is controlled with OpenZeppelin `AccessControl`:

| Role | Can |
| --- | --- |
| `DEFAULT_ADMIN_ROLE` | grant roles, pause and unpause, set the multi-signature revocation threshold (1 to 10) |
| `ISSUER_ROLE` | issue and renew passports, reinstate suspended passports |
| `VERIFIER_ROLE` | read passport, visa and crossing details, issue visas |
| `REVOKER_ROLE` | suspend, revoke or mark lost a passport, propose and vote on revocations, clear alerts, revoke visas |
| `BORDER_AGENT_ROLE` | raise alerts, record crossings and use visa entries (the gateway holds this role) |

### Run the tests

```bash
npm install
npx hardhat test          # 34 tests
npm run coverage          # test coverage report
npm run gas               # gas usage per function
npm run lint              # solhint
```

### Deploy

```bash
npm run node                 # terminal 1: local chain
npm run deploy:local         # terminal 2: factory, an Indian registry, gateway, role grant
```

To deploy to a public testnet, copy `.env.example` to `.env`, fill in an RPC URL and a funded test
wallet's private key, and run `npm run deploy:sepolia`. Use a throwaway test wallet. Never put a key
that holds real funds in `.env`.

## Layout

```
index.html, vercel.json            browser demo and its Vercel config
contracts/                         PassportRegistry.sol, PassportFactory.sol, BorderGateway.sol
test/passportregistry.test.js      Hardhat tests for all three contracts
scripts/deploy.js                  deployment script
hardhat.config.js                  compiler (0.8.20) and network settings
```

## Limitations

- **Not private.** Role checks on read functions stop other contracts from calling them, but anyone
  can read a public blockchain's stored data directly. The biometric field is a hash of a few guessable
  values (name, date of birth, country), which can be brute-forced. A real system would keep personal
  data off-chain and put only salted commitments on-chain.
- **Not audited.** Use it on a local chain or a testnet only.
- **The browser demo is a simulation.** It shows the ideas, not a deployed network.

## License

MIT
