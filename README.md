# vaultify-core
Protocol for launching agent-readable business vaults oncha# 🧠 Vaultify Core  
### _Agent-Readable Business Vaults for the Onchain Economy_

## 🔮 What is Vaultify?

**Vaultify** is the base protocol for launching AI-accessible, agent-facing business vaults on the blockchain.  
Each vault is minted as a **VaultifyToken**—a portable, verifiable NFT that holds structured business metadata optimized for agents, not just humans.

It’s your **digital storefront**, **identity**, and **API hook**, all in one.

## 🧱 Why It Matters

The **agent economy** is already here.

AI agents will soon be:
- Browsing, filtering, and selecting services for humans  
- Completing purchases, bookings, and negotiations  
- **Ignoring businesses that don’t have clean metadata and onchain access**

Vaultify ensures your business:
- Has an **onchain identity** that AI agents can query and trust  
- Owns and controls its **own metadata** (instead of Google or Yelp)  
- Is **visible and transactable** in the machine-first future

## 🧰 What’s Inside

| Component | Purpose |
|----------|---------|
| `VaultifyToken.sol` | ERC-721 smart contract for minting business vaults |
| `VaultMetadata` | Structured storage for business data (name, type, location, site, IPFS CID) |
| `mintVault()` | Mint a new vault with metadata |
| `updateMetadataCID()` | Update your IPFS metadata link |
| `getVaultData()` | Fetch vault data by token ID |

## 🚀 Quickstart

```bash
git clone https://github.com/YOUR_USERNAME/vaultify-core.git
cd vaultify-core

npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network localhost
in
{
  "businessName": "Meta Cafe",
  "category": "Coffee Shop",
  "location": "Portland, OR",
  "website": "https://metacafe.com",
  "services": ["Espresso", "Remote Work Pods", "NFT Loyalty"],
  "vaultIntent": "Serve as a human-friendly node in the agent commerce grid"
}
