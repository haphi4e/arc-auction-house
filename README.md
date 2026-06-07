# arc-auction-house

English auction with USDC bids, auto-settle, and reserve price

## Built for Arc Blockchain

- **Chain ID:** 5042002
- **RPC:** https://rpc.testnet.arc.network
- **Explorer:** https://testnet.arcscan.app
- **Gas Token:** USDC (6 decimals)

## Smart Contract: AuctionHouse

### Features
- `createAuction()`
- `bid()`
- `settle()`
- `cancelAuction()`
- `deposit()` — Deposit USDC into the contract
- `withdrawAll()` — Owner withdraws all USDC

## Development

```bash
cd contracts
forge install
forge build
forge test -vv
```

## Deploy to Arc Testnet

```bash
cd contracts
forge create src/AuctionHouse.sol:AuctionHouse \
  --rpc-url https://rpc.testnet.arc.network \
  --private-key $PRIVATE_KEY \
  --constructor-args 0x3600000000000000000000000000000000000000 \
  --legacy
```

## License

MIT
