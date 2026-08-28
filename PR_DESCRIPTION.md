## Add Farcaster Wallet Package

Implements a complete wallet integration for the Farcaster client, supporting ETH transfers, ERC-20 token management, and message signing.

### Features

**Core Wallet Service** (`WalletService`):
- Create new wallets or import existing ones via private key
- Get ETH balance and send ETH transactions
- Get token info (symbol, name, decimals, balance)
- Send ERC-20 tokens (USDT, USDC, WETH pre-configured)
- Sign messages

**React Components**:
- `WalletProvider` - Context provider for wallet state management
- `Balance` - Displays current wallet address and ETH balance
- `SendTransaction` - Form for sending ETH with recipient amount inputs
- `TokenManager` - View and send ERC-20 tokens from a curated list

**Architecture**:
- Uses `ethers.js` v6 for blockchain interactions
- Singleton pattern for `WalletService` to maintain one wallet instance
- React hooks-based context system consistent with existing packages
- TypeScript strict mode with full type definitions

### Usage Example

```tsx
import { WalletProvider, Balance, SendTransaction, TokenManager } from 'farcaster-wallet';

function WalletScreen() {
  return (
    <WalletProvider>
      <Balance />
      <SendTransaction />
      <TokenManager />
    </WalletProvider>
  );
}
```

### Package Structure

```
packages/farcaster-wallet/
├── src/
│   ├── core/
│   │   ├── wallet.ts          # Singleton accessor + types
│   │   └── wallet-service.ts   # Core wallet logic (ethers.js)
│   ├── components/
│   │   ├── WalletProvider.tsx  # React context
│   │   ├── Balance.tsx         # Balance display
│   │   ├── SendTransaction.tsx # ETH transfer form
│   │   └── TokenManager.tsx    # ERC-20 token manager
│   └── index.ts               # Main export
├── package.json
└── tsconfig.json
```

### Technical Details

- **Dependencies:** `ethers@^6.7.0`, `react@19`
- **Build:** TypeScript compilation to `dist/`
- **License:** MIT (matches monorepo convention)
- **Conventions:** Follows existing package structure (tsconfig, scripts)
