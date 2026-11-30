# Entry Point dispatch and failed decodes

`decodeTransaction` (`src/decode.ts`) decides whether a transaction is Account Abstraction before it tries the merged artifact ABI. This page records that decision and the `success: false` results around it.

Verified against `src/decode.ts`, `src/cli.ts`, `src/electron-main.ts`, and `viem@2.46.2` (`viem/account-abstraction`), the version locked in `pnpm-lock.yaml`.

## Which transaction enters this branch

The branch runs only when both of these are true:

1. `tx.input` is present and is not `0x`. An empty payload returns first, with `success: false` and `error` set to `This is a simple ETH transfer with no data.`
2. `tx.to` lowercases to Entry Point 0.7.

The compared address is `entryPoint07Address`:

`0x0000000071727De22E5E9d8BAf0edAc6f37da032`

The same viem module also exports these addresses. `src/decode.ts` does not import them, so a transaction to one of them stays on the generic direct-call path:

| Version | Address constant | Address |
|---------|------------------|---------|
| 0.6 | `entryPoint06Address` | `0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789` |
| 0.8 | `entryPoint08Address` | `0x4337084D9E255Ff0702461CF8895CE9E3b5Ff108` |
| 0.9 | `entryPoint09Address` | `0x433709009B8330FDa32311DF1C2AFA402eD8D009` |

A contract-creation transaction has no `tx.to`. Non-empty creation calldata misses this branch and misses the direct-call branch (`tx.to` is required there too), so the result is `Could not decode transaction.`

## The ABI used on this branch

Calldata to the 0.7 address is decoded with `entryPoint07Abi` and nothing else. That ABI has 18 functions. Selectors below are `toFunctionSelector` on those ABI items.

| Selector | Signature | What `decode.ts` does |
|----------|-----------|------------------------|
| `0x765e827f` | `handleOps((address,uint256,bytes,bytes,bytes32,uint256,bytes32,bytes,bytes)[],address)` | Stays in this branch and unwraps UserOps |
| `0x70a08231` | `balanceOf(address)` | Leaves the branch, then matches the merged ABI |
| `0x01ffc9a7` | `supportsInterface(bytes4)` | Leaves the branch, then matches the merged ABI |
| `0x0396cb60` | `addStake(uint32)` | Leaves the branch, then fails |
| `0x850aaf62` | `delegateAndRevert(address,bytes)` | Leaves the branch, then fails |
| `0xb760faf9` | `depositTo(address)` | Leaves the branch, then fails |
| `0xfc7e286d` | `deposits(address)` | Leaves the branch, then fails |
| `0x5287ce12` | `getDepositInfo(address)` | Leaves the branch, then fails |
| `0x35567e1a` | `getNonce(address,uint192)` | Leaves the branch, then fails |
| `0x9b249f69` | `getSenderAddress(bytes)` | Leaves the branch, then fails |
| `0x22cdde4c` | `getUserOpHash((address,uint256,bytes,bytes,bytes32,uint256,bytes32,bytes,bytes))` | Leaves the branch, then fails |
| `0xdbed18e0` | `handleAggregatedOps(((address,uint256,bytes,bytes,bytes32,uint256,bytes32,bytes,bytes)[],address,bytes)[],address)` | Leaves the branch, then fails |
| `0x0bd28e3b` | `incrementNonce(uint192)` | Leaves the branch, then fails |
| `0x0042dc53` | `innerHandleOp(bytes,((address,uint256,uint256,uint256,uint256,uint256,uint256,address,uint256,uint256),bytes32,uint256,uint256,uint256),bytes)` | Leaves the branch, then fails |
| `0x1b2e01b8` | `nonceSequenceNumber(address,uint192)` | Leaves the branch, then fails |
| `0xbb9fe6bf` | `unlockStake()` | Leaves the branch, then fails |
| `0xc23a5cea` | `withdrawStake(address)` | Leaves the branch, then fails |
| `0x205c2878` | `withdrawTo(address,uint256)` | Leaves the branch, then fails |

`stateMutability` is not consulted. A `view` selector in `tx.input` is handled the same way as a state-changing one.

`handleAggregatedOps` is on this ABI. viem decodes an empty `opsPerAggregator` plus a beneficiary as that function name. The decoder then drops that result because the name is not `handleOps`.

## `handleOps`

The packed UserOp tuple, in order, is `sender`, `nonce`, `initCode`, `callData`, `accountGasLimits`, `preVerificationGas`, `gasFees`, `paymasterAndData`, `signature`. The second argument is `beneficiary`.

The unwrap reads `sender`, `nonce`, `callData`, and `beneficiary`. The other UserOp fields stay on the decoded struct and are not logged or turned into calls.

An empty `ops` array still returns `success: true`. `calls` and `summary` are set to `undefined` (`calls` is kept only when `calls.length > 0`). With verbose on, the body still contains `User Operations: 0`. `abiUsed` stays unset, so the verbose header has `Artifacts dir:` and no `ABI:` line. `gasUsed` and `gasPriceGwei` are still properties of this success object; each value is `undefined` when the client had neither `receipt.gasUsed` / `effectiveGasPrice` nor `tx.gasPrice`. Verbose output adds the gas line only when at least one of those figures exists.

Each UserOp is unwrapped inside its own `try`. A throw there — the usual one is `callData` that is not SimpleAccount `execute` or `executeBatch` — does not fail the bundle. Earlier UserOps keep the calls they already produced. Verbose mode appends `Call data: ` plus the first 20 characters of that `callData` plus `...`.

A throw outside that `try` (the `entryPoint07Abi` decode itself, or reading `ops.length`) fails the whole `decodeTransaction`.

## Selectors that become a normal call

`balanceOf` (`0x70a08231`) and `supportsInterface` (`0x01ffc9a7`) are also on the merged artifact ABI (104 functions with the checked-in artifacts). After the Entry Point branch declines them, the generic direct-call path decodes them and returns `success: true`.

Checked with `getMergedAbi()` on this tree:

| Call | Values come from | Label source |
|------|------------------|--------------|
| `balanceOf(address)` | The Entry Point input (the account) | The first merged function named `balanceOf`. On this tree that is `artifacts/KAMI1155C.sol/KAMI1155C.json` (`account`, `id`), so the single value is labeled `account`. `KAMI721C.json` names its one-address `balanceOf` input `owner` and is visited later. |
| `supportsInterface(bytes4)` | The 4-byte interface id, kept whole (`formatArg` truncates `0x` strings only past 74 characters) | The only merged `supportsInterface`, labeled `interfaceId` |

The call target is `tx.to`, the Entry Point. The generic path does not set `summary`. Verbose text uses the direct-call body (`Direct call to …`, `Function: balanceOf` or `Function: supportsInterface`, `Args:`). `abiUsed` is `{ source: 'merged', functionCount: 104 }` when the artifact merge loaded.

These two cards are generic ABI reads of the Entry Point address (`balanceOf` is the ERC-20 selector, `supportsInterface` is the ERC-165 selector). The UserOp unwrap does not run for them.

## Selectors that fail closed

The other 15 signatures decode under `entryPoint07Abi`, then miss SimpleAccount `execute` / `executeBatch`, then miss the merged ABI. `decodeToCallSummary` swallows the miss. The function returns:

```ts
{ success: false, error: 'Could not decode transaction.' }
```

`depositTo` (`0xb760faf9`) is the common case: a real Entry Point deposit still produces that string. The decoded name is not included.

The same string is what a non-Entry-Point transaction gets when its calldata matches neither `execute` / `executeBatch` nor the merged ABI. The viem "signature not found" error stays inside `decodeToCallSummary` and is not the `error` field.

## When viem's message is the error

`decodeFunctionData({ abi: entryPoint07Abi, data: tx.input })` is outside the per-UserOp `try` and outside the direct-call `try`. If it throws, the outer `catch` returns `{ success: false, error }` where `error` is `Error.message` unchanged. The error class name is not added.

These messages are `Error.message` from viem 2.46.2, using `entryPoint07Abi` directly. A blank line before `Version:` is part of the string.

`0x765e827f` alone:

```text
Slice starting at offset "4" is out-of-bounds (size: 4).

Version: viem@2.46.2
```

`0x765e827f` followed by 32 zero bytes:

```text
Position `32` is out of bounds (`0 < position < 32`).

Version: viem@2.46.2
```

`0xdeadbeef`:

```text
Encoded function signature "0xdeadbeef" not found on ABI.
Make sure you are using the correct ABI and that the function exists on it.
You can look up the signature here: https://4byte.sourcify.dev/?q=0xdeadbeef.

Docs: https://viem.sh/docs/contract/decodeFunctionData
Version: viem@2.46.2
```

Input shorter than four bytes, such as `0x1234`, uses that same not-found text and quotes the whole input as the signature.

`0x` never reaches this call. The empty-input return above wins first.

`getTransaction` rejections use this same outer `catch`. A `getTransactionReceipt` rejection is replaced with `null` and the decode continues.

## Gas fields on failure

`gasUsed` and `gasPriceGwei` are computed as soon as the transaction fetch returns. They are copied onto **successful** results only.

These returns omit both fields even when the receipt was already in hand:

- `This is a simple ETH transfer with no data.`
- `Could not decode transaction.`
- Any outer `catch` (`error` set to the thrown message)

`parseChainId` is separate. The CLI and the desktop call it before `decodeTransaction`. A non-numeric or non-positive chain string throws `Invalid chain ID: ` plus the original text. `decodeTransaction` takes a number and does not repeat that check.

## What each surface shows

`decodeTransaction` resolves for every case above. It does not throw for a failed decode.

| Surface | Failure | `balanceOf` / `supportsInterface` on the Entry Point |
|---------|---------|-----------------------------------------------------|
| CLI (`src/cli.ts`) | `console.error` of the `error` string, then a normal return (`process.exit` is never called) | Decoded Calls block, no Summary block |
| Desktop (`ipcMain.handle('decode')`) | `{ success: false, error }` so the renderer prints `result.error` | A normal call card whose target is the Entry Point |

## Constraints

- `Could not decode transaction.` is also the result for the 15 Entry Point methods that miss the merged ABI, including `depositTo` and `handleAggregatedOps`.
- A call card whose target is the 0.7 Entry Point and whose function is `balanceOf` or `supportsInterface` came from the generic ABI path.
- Replacing `entryPoint07Abi` or upgrading viem changes the 18 selectors and the thrown `Error.message` text. The lockfile pin checked here is `viem@2.46.2`.
