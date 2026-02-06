# Freelance Escrow - Hardhat Project

## Setup

1. Install dependencies:
```bash
npm install
```

2. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

3. Fill in your `.env` file:
- `PRIVATE_KEY`: Your deployer wallet private key
- `BASE_SEPOLIA_RPC_URL`: Base Sepolia RPC URL (default: https://sepolia.base.org)
- `BASESCAN_API_KEY`: Your Basescan API key from https://basescan.org/apis
- `USDC_ADDRESS`: USDC token address on Base Sepolia (default: 0x036CbD53842c5426634e7929541eC2318f3dCF7e)
- `CONTRACT_ADDRESS`: Leave empty, will be set after deployment

## Deploy to Base Sepolia

1. Ensure your wallet has Base Sepolia ETH for gas
2. Run deployment:
```bash
npm run deploy:base-sepolia
```

3. Copy the deployed contract address to `.env` as `CONTRACT_ADDRESS`

## Verify Contract

After deployment, verify on Basescan:
```bash
npm run verify
```

## Compile

```bash
npm run compile
```
