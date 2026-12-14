# Receipt and transaction fields

`decodeTransaction` in `src/decode.ts` pretty-prints calldata. `DecodeResult.success` means that function matched a known calldata shape (or a `handleOps` bundle with nothing further to unwrap). It does not mean the transaction executed successfully.

`DecodeResult` has no `status` field. The CLI (`src/cli.ts`) and the desktop renderer (`src/index.html`) both key off `result.success` alone. A reverted transaction that still decodes is printed as a normal result.

Verified against `src/decode.ts`, viem 2.46.2 (`TransactionReceipt.status` is `'success' | 'reverted'`, mapped from JSON-RPC `0x1` / `0x0` in `formatTransactionReceipt`), and a Base receipt fetch on 2026-12-14.

## What is fetched

For every hash the function calls, in parallel:

- `client.getTransaction({ hash })` — required. A throw here becomes `{ success: false, error: <Error.message> }`.
- `client.getTransactionReceipt({ hash })` — optional. Any throw is discarded (`.catch(() => null)`), and decoding continues.

A pending transaction can therefore still decode. `gasUsed` is omitted. `gasPriceGwei` can still be filled from `tx.gasPrice`.

## Fields that affect the result

| Source | Property | Effect |
|--------|----------|--------|
| Transaction | `input` | Calldata. Empty or `0x` returns `This is a simple ETH transfer with no data.` |
| Transaction | `to` | Compared with Entry Point 0.7. Also the direct-call target. `null` (contract creation) is described below. |
| Transaction | `from` | Copied into some direct-call summaries. |
| Transaction | `gasPrice` | Used for `gasPriceGwei` only when the receipt has no `effectiveGasPrice`. `formatUnits(..., 9)`, then the label ` Gwei`. |
| Receipt | `gasUsed` | Decimal string (`String(bigint)`), not the JSON-RPC hex quantity. |
| Receipt | `effectiveGasPrice` | Preferred source for `gasPriceGwei`. |
| UserOp (`handleOps` only) | `sender`, `nonce`, `callData` | Sender and nonce are logged when verbose. `callData` is unwrapped when it is SimpleAccount `execute` / `executeBatch`. |
| UserOp | `beneficiary` (the `handleOps` argument) | Verbose line, and the summary Beneficiary for that path. |

`gasUsed` and `gasPriceGwei` are attached on the success returns. They are omitted on the empty-input return, the `Could not decode transaction.` return, and the outer `catch`, even though the receipt may already have been fetched.

## Fields that are fetched and ignored

| Source | Property | What the tool does with it |
|--------|----------|----------------------------|
| Receipt | `status` | Nothing. `'reverted'` and `'success'` take the same calldata path. |
| Receipt | `logs` | Nothing. Events are not a summary source. |
| Receipt | `contractAddress` | Nothing. |
| Receipt | `from`, `to`, `blockNumber`, `transactionIndex` | Nothing. |
| Transaction | `value` | Nothing. This is not the verbose `Value:` line. |
| Transaction | `nonce` | Nothing. The verbose `Nonce:` line is the UserOp nonce. |
| UserOp | `initCode`, `accountGasLimits`, `preVerificationGas`, `gasFees`, `paymasterAndData`, `signature` | Present on the Entry Point 0.7 `PackedUserOperation` struct and on the TypeScript cast. No property read. `accountGasLimits` and `gasFees` stay packed `bytes32` values. The signature is not checked. |

viem's receipt formatter spreads the raw JSON-RPC object, so chain-specific keys stay on the object. A Base receipt includes `l1Fee`, `l1GasUsed`, and `l1GasPrice`. Those keys are not read, and they are not added to the gas line.

## Reverted transactions

JSON-RPC status `0x0` becomes viem `'reverted'`. If the calldata matches, the return is still `success: true`, with `calls` and `summary` describing that calldata. `gasUsed` is the gas the reverted call consumed.

The README sample on Base (`0x0e65f9293230c35cb4994fce91f44ac6360844376927e36ba2238783ba7521cc`, `https://mainnet.base.org`) currently returns:

- `status`: `0x1` (viem `'success'`)
- `gasUsed`: `0x1f7d2`, which is the decimal `128978` the decoder shows
- `logs`: 3 entries
- `to`: Entry Point `0x0000000071727De22E5E9d8BAf0edAc6f37da032`
- `contractAddress`: `null`

The decoder can show `128978`. It does not print `success`, `0x1`, or the logs. The same calldata with status `0x0` would still take the success return.

## Logs and artifact events

`loadMergedAbiFromArtifacts` (`src/artifacts.ts`) keeps ABI items with `type: "function"` only. Checked-in `artifacts/KAMI721C.sol/KAMI721C.json` includes a `Transfer` event (9 events and 59 errors sit beside 70 functions in that file). Those events are dropped at merge time, and `decodeTransaction` never reads `receipt.logs`, so a `Transfer` log cannot fill or correct `summary`.

Summary amounts come from decoded `transfer` / `transferFrom` arguments.

## ETH value

`tx.value` is never read.

On `handleOps`, the verbose `Value:` / batch value lines are `formatEther` of the SimpleAccount `execute` / `executeBatch` value arguments, followed by the literal ` ETH`.

Direct `execute` binds that argument as `_value` and leaves it out of `verboseOutput`. Direct `executeBatch` does the same with `_values`.

## Contract creation

`tx.to === null` with non-empty `input` misses both the Entry Point comparison and the direct-call guard (`if (tx.to && tx.input && tx.input !== '0x')`). The function then returns `{ success: false, error: "Could not decode transaction." }` and does not copy gas fields.

Empty `input` is handled first, before `to` is inspected, so a creation with empty input gets `This is a simple ETH transfer with no data.`

`getContractNameFromInitCode` runs only when a decoded `deploy` argument is present. A top-level creation is not labeled `deploy (Name)`.
