# HyperSettle

Cross-chain netting and settlement engine with encrypted amounts, built on FHENIX CoFHE.

## Problem

Cross-chain rebalancing today exposes sensitive financial data on-chain: deposit amounts, invoice values, and settlement flows are all publicly visible. This leaks trading intent, enables frontrunning, and reveals counterparty relationships.

## How It Works

A hub-and-spoke netting engine where all financial amounts are encrypted using FHE:

- **Spokes** live on any EVM chain (Arbitrum, Optimism, Base, etc.). Users deposit tokens and create invoices on their local spoke.
- **Hub** runs the netting algorithm on encrypted values. Deposits are matched against invoices using homomorphic operations -- no one sees the underlying amounts, not even the hub contract.
- **Settlements** are dispatched back to spokes with encrypted amounts, decrypted only at execution time.

CoFHE is chain-agnostic -- any EVM chain can use it by importing `@fhenixprotocol/cofhe-contracts/FHE.sol`. No dedicated FHE chain required. Spokes and hub deploy on existing rollups.

## Netting Algorithm

1. **Deposit**: User locks tokens on a spoke, registers a deposit intent on the hub (amount encrypted as `euint64`)
2. **Invoice**: User on a different chain requests tokens, creating an invoice on the hub (amount encrypted)
3. **Discount**: Time-based discount incentivizes faster settlement -- older deposits earn higher rewards
4. **Matching**: Hub iterates deposits against an invoice using `FHE.min()`, `FHE.sub()`, `FHE.select()` -- all on ciphertext
5. **Liquidity check**: Hub verifies encrypted custodied assets cover the settlement via `FHE.ge()`
6. **Settlement dispatch**: Hub creates a settlement record and sends the encrypted amount to the destination spoke
7. **Execution**: Spoke decrypts the settlement amount and transfers tokens to the recipient

### FHE Operations

| Operation | Usage |
|---|---|
| `FHE.add()` | Accumulate deposit coverage |
| `FHE.sub()` | Deduct matched amounts from remaining invoice |
| `FHE.mul()` | Compute discount rewards |
| `FHE.div()` | Divide by plaintext denominator (discount basis points) |
| `FHE.min()` | Cap coverage by available deposit |
| `FHE.ge()`, `FHE.gt()` | Liquidity sufficiency checks |
| `FHE.select()` | Branchless conditional logic (both paths evaluated, result selected) |
| `FHE.allowThis()` | Grant contract access to ciphertext handles |
| `FHE.allow()` | Grant spoke access to settlement ciphertext |

### Matching Loop

FHE contracts cannot branch on encrypted conditions. The matching loop uses fixed iteration counts with `FHE.select()` guards:

```solidity
for (uint32 i = 0; i < maxDeposits; i++) {
    euint64 depositPower = deposits[i].amount;
    ebool shouldProcess = FHE.and(FHE.gt(remaining, zero), FHE.gt(depositPower, zero));

    euint64 coverage = FHE.min(depositPower, remaining);
    coverage = FHE.select(shouldProcess, coverage, zero);

    remaining = FHE.select(shouldProcess, FHE.sub(remaining, coverage), remaining);
    deposits[i].amount = FHE.select(shouldProcess, FHE.sub(depositPower, coverage), depositPower);
}
```

## Architecture

```
  Arbitrum              Base                Any EVM Chain
 ┌──────────┐      ┌──────────┐          ┌──────────┐
 │  Spoke A │      │  Spoke B │   ...    │  Spoke N │
 │ deposit() │      │ deposit() │          │ deposit() │
 │ invoice() │      │ invoice() │          │ invoice() │
 └────┬─────┘      └────┬─────┘          └────┬─────┘
      │                  │                      │
      │         Hyperlane / Cross-chain Messaging
      │                  │                      │
      └──────────┬───────┴──────────────────────┘
                 │
          ┌──────▼──────┐
          │  Hub Chain   │
          │ NettingEngine│──── FHE ops ────► FHENIX CoFHE
          │  (Solidity)  │◄── results ──────  Coprocessor
          └──────────────┘
```

## Encrypted State

| Data | Encrypted? | Type |
|---|---|---|
| Deposit amounts | Yes | `euint64` |
| Invoice amounts | Yes | `euint64` |
| Custodied assets per domain | Yes | `euint64` |
| Settlement amounts | Yes | `euint64` |
| Deposit rewards | Yes | `euint64` |
| Epoch numbers | No | `uint48` |
| Domain IDs | No | `uint32` |
| Ticker hashes | No | `bytes32` |
| Intent IDs | No | `bytes32` |
| Recipient addresses | No | `address` |
| Discount parameters | No | `uint24` |

## Cross-Chain Messaging

Spokes communicate with the hub via **Hyperlane**:

- **Deposit/Invoice**: Spoke encrypts amount client-side using `cofhejs`, sends encrypted handle + proof to hub via `Mailbox.dispatch()`
- **Settlement**: Hub sends encrypted settlement handle to destination spoke via `Mailbox.dispatch()`
- **Execution**: Spoke decrypts the settlement amount and transfers tokens to the recipient

Cross-chain encrypted handles use `externalEuint64` -- a portable ciphertext reference verified on the destination chain.

## References

- [FHENIX CoFHE Docs](https://cofhe-docs.fhenix.zone)
- [CoFHE Architecture](https://www.fhenix.io/blog/cofhe-architecture)
- [cofhejs SDK](https://github.com/FhenixProtocol)
- [Hyperlane Docs](https://docs.hyperlane.xyz)
