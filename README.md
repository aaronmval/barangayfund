# Barangay Fund Manager

A Stellar testnet governance app for managing barangay treasury fund requests with council voting and multi-signature fund release.

## Problem

Barangay and community funds often need transparency, shared approval, and a clear release process. A single person controlling emergency or public funds creates risk: approvals can be informal, records can be scattered, and fund transfers can be hard to audit.

Barangay Fund Manager addresses this by putting the fund request flow on Stellar testnet. Council members can create proposals, vote on releases, and execute treasury payments only after enough council signatures are collected.

## How It Works

1. A council member connects a Freighter wallet on Stellar testnet.
2. The treasury dashboard shows the barangay vault address and XLM balance.
3. A user can deposit XLM into the treasury.
4. A council member creates a fund request with a title, description, amount, and recipient address.
5. Council members vote on active proposals.
6. Once approved, the app prepares a treasury payment XDR.
7. Council members co-sign the XDR until it reaches the required threshold.
8. The fully signed XDR is submitted to Stellar and releases funds to the recipient.

The main app route is:

```txt
http://localhost:3000/barangay
```

## How It Uses Stellar

- Stellar testnet is used for real signed transactions.
- Freighter is used for wallet connection and transaction signing.
- Stellar classic payments are used for XLM deposits and treasury fund releases.
- Stellar account multi-signature is used for treasury control.
- The treasury account has council signers and a 3-of-5 threshold for payments.
- The frontend builds, signs, co-signs, validates, cleans duplicate signatures, and submits transaction XDRs.
- A Soroban contract is deployed on testnet and used as part of the workshop project setup.

## Track

Track 5 Social Impact

## Tech Stack

- Framework: Next.js 16, React 19, TypeScript, Tailwind CSS
- Stellar SDK: `@stellar/stellar-sdk` v15.1.0
- Wallet: `@stellar/freighter-api` v6.0.1
- Smart contracts: Soroban Rust SDK v22
- Network: Stellar testnet

## Setup & Run

### Prerequisites

- Node.js 20+
- npm
- Freighter browser extension
- Freighter wallet switched to Test Net
- Rust and Stellar CLI, only if rebuilding or redeploying the Soroban contract

### Run the frontend

```bash
git clone [your-public-repo-url]
cd Brgy-Fund-Manager/web
npm install
npm run dev
```

Open:

```txt
http://localhost:3000/barangay
```

### Environment variables

Create `web/.env.local`:

```env
NEXT_PUBLIC_CONTRACT_ID=CAW6BQKZIAQOMGHLNQBNHADPSJT5FZZIYHW2WBOLL6WCIJ3XTH7VPAPS
NEXT_PUBLIC_TREASURY_ADDRESS=GCWUNP6SHY46B5UBCTROFNVFKPCGX3EE2C32ZHZRGZZRZ4XRB7WHURHD
```

### Optional contract build/test

From the repo root:

```bash
cargo test
```

To deploy the included Soroban contract again:

```powershell
.\scripts\deploy.ps1
```

## Network Details

- Network: Stellar testnet
- RPC URL: `https://soroban-testnet.stellar.org`
- Horizon URL: `https://horizon-testnet.stellar.org`
- Contract ID: `CAW6BQKZIAQOMGHLNQBNHADPSJT5FZZIYHW2WBOLL6WCIJ3XTH7VPAPS`
- Treasury address: `GCWUNP6SHY46B5UBCTROFNVFKPCGX3EE2C32ZHZRGZZRZ4XRB7WHURHD`
- Treasury threshold: 3 council signatures required for fund release payments

## Team

- Aaron Mark Valiente - @[github-username]

## Known Limitations

- The project runs locally; no hosted live URL is included yet.
- The root route still contains workshop starter payment tools. Judges should open `/barangay` for the submitted app.
- Council signer keys were generated for testnet demo purposes.
- The app is a workshop prototype and should not be used for real public funds without production security review.

## License

MIT
"# barangayfund" 
