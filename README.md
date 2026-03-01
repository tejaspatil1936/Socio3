# Socio3

A decentralized, Instagram-style social media dApp where posts live on IPFS, ownership and social graph data live on Ethereum, and tipping moves ETH directly between wallets.

## Overview

Socio3 replaces the typical social network backend with a combination of a public blockchain, IPFS, and Firebase. There is no traditional login: users authenticate by connecting a MetaMask wallet. When a user creates a post, the media is uploaded to IPFS and the resulting content hash is written to an Ethereum smart contract together with the author's address and a timestamp. Likes, follows, and tips are also recorded on-chain through a second contract, while comments and low-value social reads are served from Firebase Firestore to keep the app responsive and avoid paying gas for every interaction.

The project targets the Sepolia testnet and is built as two coordinated pieces: a Hardhat workspace for the Solidity contracts at the repository root, and a Vite/React single-page app in `frontend/`.

## Features

- **Wallet-based authentication** — no passwords or email; identity is the connected MetaMask address.
- **Decentralized posts** — media stored on IPFS via Pinata, with the IPFS hash, author, and timestamp recorded on-chain in `PostContract`.
- **Social graph on-chain** — follow/unfollow, like/unlike, and follower/following counts tracked in `SocialContract`.
- **Crypto tipping** — `tipPost` sends ETH directly to a post's author and records cumulative tips per post and per recipient.
- **Decentralized profiles** — `ProfileContract` maps wallet addresses to unique on-chain usernames, with profile images, bio, and social links stored as JSON on IPFS.
- **Off-chain social layer** — likes, comments, saved posts, and post settings are mirrored through Firebase Firestore for real-time reads/writes without gas costs.
- **Trending discovery** — dedicated hooks/services (`useTrending`, `trendingService`) surface trending creators and top posts.
- **Search** — client-side search over posts and users (`useSearch`, `SearchModal`).

## Tech Stack

### Frontend
- React 19 with Vite 7
- React Router DOM 7
- Tailwind CSS 4
- Framer Motion
- Ethers.js v6 (wallet connection, contract calls)

### Backend / Data
- Firebase Firestore (likes, comments, saved posts, post settings, trending data)
- IPFS via Pinata (media and profile JSON storage)

### Blockchain
- Solidity ^0.8.28 (`PostContract`, `SocialContract`), ^0.8.19 (`ProfileContract`)
- Hardhat 2 + Hardhat Ignition (compilation, testing, deployment)
- Ethereum Sepolia testnet

## Architecture

```
MetaMask wallet
      |
      v
React frontend (Vite) --ethers.js--> PostContract / SocialContract / ProfileContract (Sepolia)
      |                                        |
      |                                        v
      |                                 IPFS hash + author + timestamp
      v
Firebase Firestore <---- likes, comments, saved posts, trending stats, post settings
      |
      v
Pinata (IPFS) <---- post media, profile images, profile JSON
```

Data is deliberately split by cost and consistency needs:

| Concern | Where it lives | Why |
|---|---|---|
| Post ownership, IPFS hash, timestamp | `PostContract` (Ethereum) | Needs to be permanent and verifiable |
| Follows, likes, tips (financial) | `SocialContract` (Ethereum) | Tips move real value; follow/like state benefits from tamper-proof counts |
| Usernames, profile metadata | `ProfileContract` (Ethereum) + IPFS | Usernames must be globally unique and permanent |
| Comments, saved posts, post settings, trending stats | Firebase Firestore | High write frequency; free and instant, doesn't need blockchain guarantees |
| Media, profile images, profile JSON | IPFS via Pinata | Content-addressed storage, decoupled from any single server |

## Project Structure

```
Socio3/
├── contracts/                  # Solidity smart contracts
│   ├── PostContract.sol        # Post creation, retrieval, per-author queries
│   ├── SocialContract.sol      # Follows, likes, tipping
│   ├── ProfileContract.sol     # On-chain usernames and profile pointers
│   └── Lock.sol                # Hardhat's default sample contract
├── ignition/modules/           # Hardhat Ignition deployment modules
├── scripts/deploy.js           # Deploys PostContract/SocialContract, writes ABIs to frontend
├── test/Socio3.js              # Hardhat/Chai tests for PostContract and SocialContract
├── firestore.rules             # Firestore security rules
├── hardhat.config.js           # Solidity version, networks (Sepolia, localhost), paths
├── setup.js                    # One-shot install/compile/test/deploy convenience script
└── frontend/                   # React (Vite) single-page application
    └── src/
        ├── components/         # PostCard, TipModal, EditProfileModal, Navbar, etc.
        ├── pages/               # Home, Explore, Search, Upload, Wallet, Post, Profile
        ├── context/             # Web3Context (wallet connection, provider/signer state)
        ├── hooks/               # useContracts, usePosts, useTrending, useSearch, useFollow, ...
        ├── services/            # firebaseService, tipService, trendingService, profileService, ...
        └── config/              # contracts.js, deployedContracts.json, firebase.js, pinata.js
```

## Getting Started

### Prerequisites
- Node.js v18 or higher
- MetaMask browser extension
- A Pinata account (IPFS pinning) and a Firebase project (Firestore)
- Sepolia test ETH if deploying or interacting with the live testnet contracts

### Environment variables

Two separate `.env` files are used. The root `.env` (see `.env.example`) is read by Hardhat via `dotenv` for compiling/deploying contracts:

| Variable | Purpose |
|---|---|
| `INFURA_PROJECT_ID` | RPC provider ID (referenced by config) |
| `PRIVATE_KEY` | Deployer wallet key for Sepolia deployments |
| `ETHERSCAN_API_KEY` | Contract verification |
| `PINATA_API_KEY` / `PINATA_API_SECRET` / `PINATA_JWT` | IPFS pinning credentials |
| `FIREBASE_*` | Firebase project configuration |

The frontend `.env` (see `frontend/.env.example`) is read by Vite via `import.meta.env` and mirrors the Pinata and Firebase variables with a `VITE_` prefix, e.g. `VITE_PINATA_JWT`, `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_PROJECT_ID`, etc. These are consumed directly in `frontend/src/config/pinata.js` and `frontend/src/config/firebase.js`.

### Run locally

```bash
# 1. Install root (Hardhat) dependencies
npm install

# 2. Install frontend dependencies
cd frontend && npm install && cd ..

# 3. Copy and fill in environment files
cp .env.example .env
cp frontend/.env.example frontend/.env

# 4. Compile and test the contracts
npx hardhat compile
npx hardhat test

# 5. Start a local chain and deploy (writes ABIs/addresses to frontend/src/config/deployedContracts.json)
npx hardhat node
npx hardhat run scripts/deploy.js --network localhost

# 6. Start the frontend
cd frontend
npm run dev
```

Alternatively, `node setup.js` runs install, compile, test, and a local deploy in one step.

### Build

```bash
cd frontend
npm run build
```

### Deploying contracts to Sepolia

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

or with Hardhat Ignition:

```bash
npx hardhat ignition deploy ./ignition/modules/Socio3.js --network sepolia
```

`scripts/deploy.js` deploys `PostContract` and `SocialContract` and writes their addresses and ABIs to `frontend/src/config/deployedContracts.json`, which `frontend/src/config/contracts.js` imports directly. `ProfileContract` has its own Ignition module (`ignition/modules/ProfileContract.js`) and its deployed address/ABI is tracked separately in the same JSON file.

## Usage

1. Connect a MetaMask wallet from the navbar.
2. Create a profile with a unique username (enforced by `ProfileContract`), avatar, and bio.
3. Upload a post: media is pinned to IPFS through Pinata, then the hash is written on-chain via `createPost`.
4. Browse the Home feed and Explore page, like posts, follow creators, and send ETH tips directly from a post.
5. View a wallet's posts, followers, and tips received from a Profile page, or open a single post via its dedicated route (`/post/:postId/:authorAddress`).

## Design Decisions

- **Split ledger, not one blockchain-for-everything**: financial and ownership data (post hashes, follows, likes, tips) is on-chain in `PostContract`/`SocialContract`, while high-frequency, low-value social data (comments, saved posts, trending stats, post settings) is kept in Firestore. This avoids charging users gas for actions like commenting while still making authorship and tipping tamper-proof.
- **Usernames as a separate on-chain contract**: `ProfileContract` enforces global username uniqueness (3–20 chars) through an address-to-username and username-to-address mapping pair, with `validUsername` guarding both creation and updates so a username can't be squatted while still belonging to its previous owner.
- **Deployment writes directly into the frontend**: `scripts/deploy.js` serializes each contract's address and ABI straight into `frontend/src/config/deployedContracts.json`, so the frontend's `contracts.js` never hardcodes addresses and stays in sync with whatever was last deployed.
- **Dual environment files**: because Vite only exposes variables prefixed with `VITE_` to client code, the same credentials (Pinata, Firebase) are duplicated between the root `.env` (used by Hardhat/Node scripts) and `frontend/.env` (used by the browser bundle) rather than sharing one file.

## Future Improvements

- `firestore.rules` currently allows open read/write access to all documents (`allow read, write: if true`), which is flagged in the file itself as a development-only setting that needs to be locked down before production use.
- `hardhat.config.js` references `process.env.PRIVATE_KEY` for the Sepolia network but the RPC URL is hardcoded to a public endpoint rather than reading `INFURA_PROJECT_ID` from `.env.example`, despite the variable being documented there.
- Comments are currently described as Firestore-only (per `FIREBASE_SETUP.md`); there is no on-chain comment contract, so comment history is not portable outside this app's Firebase project.

## License

The root `package.json` declares an ISC license. No `LICENSE` file is currently present in the repository.
