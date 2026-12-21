# Transaction hash input

The CLI, the desktop window, and `decodeTransaction` all fetch a transaction by hash. None of those paths checks that the string is a 32-byte `0x` hash before the RPC call. The desktop page trims surrounding whitespace. The CLI and `decodeTransaction` send the string unchanged.

Verified on 2026-12-21 against `src/cli.ts`, `src/index.html`, `src/electron-main.ts`, `src/decode.ts`, viem 2.46.2 (`getTransaction`, `getTransactionReceipt`, `TransactionNotFoundError`), and `https://mainnet.base.org`.

## Who touches the hash

| Surface | File | What happens to the hash |
|---------|------|--------------------------|
| CLI | `src/cli.ts` | Commander requires one positional `<hash>`. The action passes that string to `decodeTransaction` with no trim and no format check. |
| Desktop page | `src/index.html` | On click, the page reads `#hash`, calls `trim()`, and stops with `Please enter a transaction hash.` when the result is empty. A non-empty trimmed string is sent over IPC. |
| Desktop main | `src/electron-main.ts` | The `decode` handler forwards the hash to `decodeTransaction`. It does not trim. |
| Decoder | `src/decode.ts` | `decodeTransaction` passes `hash` to `client.getTransaction({ hash })` and `client.getTransactionReceipt({ hash })`. |

`parseChainId` trims the chain id (`"  8453  "` is Base). The hash has no matching trim inside `decodeTransaction`.

TypeScript types the argument as `` `0x${string}` ``. That cast is erased at runtime. A missing `0x` prefix still reaches the RPC client.

## What viem does with the hash

`getTransaction` in viem 2.46.2 does not call `isHash`. When `hash` is a non-empty string, it sends `eth_getTransactionByHash` with that string as the only parameter.

An empty string is falsy, so `if (hash)` skips the request. With no block identifier either, viem throws `TransactionNotFoundError` with no hash in the constructor. The message is:

```text
Transaction could not be found.

Version: viem@2.46.2
```

`decodeTransaction("", 8453, false)` returned that text on 2026-12-21. The CLI never sends an empty hash: a missing positional argument is Commander’s `error: missing required argument 'hash'` and exit status 1. The desktop page never sends an empty hash after trim.

`getTransactionReceipt` always sends `eth_getTransactionReceipt`. A throw from that call is discarded (`.catch(() => null)`), so a bad hash fails on the transaction fetch.

## Measured Base results

These calls used chain `8453` and the default Base URL `https://mainnet.base.org`. The sample hash is the README transaction `0x0e65f9293230c35cb4994fce91f44ac6360844376927e36ba2238783ba7521cc`.

| Hash string | Result |
|-------------|--------|
| Sample, `0x` + 64 lowercase hex | Decoded. `transferFrom`, `0.02475 USDC`, `gasUsed` `128978`. |
| Same 64 hex digits in uppercase, `0x` kept | Same decode. |
| `0X` plus the 64 hex digits | Same decode. |
| The 64 hex digits with the `0x` prefix removed | Same decode, including `gasUsed` `128978`. A direct `eth_getTransactionByHash` to the same host also returned the transaction. |
| Sample with a leading space, trailing space, trailing newline, or an interior space | `success: false`. viem `InvalidParamsRpcError`. |
| Sample wrapped in `"` quotes | Same invalid-params error. |
| `0xabc`, `0x`, `0`, `not-a-hash`, 63 hex digits, 65 hex digits, or 64 hex digits plus one extra `a` | Same invalid-params error. |
| `0x` plus 64 `a` digits, or 64 zero digits | `Transaction with hash "<that string>" could not be found.` plus the viem version line. |
| Empty string | `Transaction could not be found.` (see above). No RPC hash was sent. |

The CLI printed the same outcomes for the sample, the uppercase sample, the `0X` sample, the unprefixed sample, and the sample with a leading space. Decode failures still exit 0. The leading-space run wrote the full viem message to stderr, including the request body with the space still in `params`.

A well-formed hash that is absent on that chain uses the not-found sentence. The Base sample decoded on chain `1` returned `Transaction with hash "0x0e65f9293230c35cb4994fce91f44ac6360844376927e36ba2238783ba7521cc" could not be found.`

## Invalid-params message

For a hash the Base node rejects, `decodeTransaction` returns `success: false` and this `error` text (the `0xabc` case):

```text
Invalid parameters were provided to the RPC method.
Double check you have provided the correct parameters.

URL: https://mainnet.base.org
Request body: {"method":"eth_getTransactionByHash","params":["0xabc"]}

Details: Invalid params
Version: viem@2.46.2
```

The CLI prints that string after `❌ Error:`. The desktop page writes `result.error` into `#output`. The request body is the hash that was actually sent, so a leading space or a quote character shows up there.

A raw JSON-RPC call to `https://mainnet.base.org` with hash `0x` returned `{"code":-32602,"message":"Invalid params","data":"invalid string length at line 1 column 4"}`. viem surfaces that as the invalid-params message above. The `data` field is not copied into `DecodeResult.error`.

## Desktop trim versus CLI

The desktop click handler trims before IPC. A padded paste is sent without the surrounding spaces, so the main process receives the same string as an unpadded hash.

The same padded string on the CLI is sent as typed. Quote the argument if the shell would otherwise split it:

```bash
pnpm --silent start " 0x0e65f9293230c35cb4994fce91f44ac6360844376927e36ba2238783ba7521cc"
```

That command failed on 2026-12-21 with the invalid-params message. The unpadded sample succeeded.

Whitespace-only input in the desktop field is treated as empty (`Please enter a transaction hash.`). The button stays enabled. No IPC call is made.

## Constraints

- Paste a 32-byte hash. Uppercase hex, a `0X` prefix, and a missing `0x` prefix decoded on Base in this measurement. Other RPC hosts can reject those forms. The tool does not normalize the string first.
- Trim the hash yourself when using the CLI or when calling `decodeTransaction` directly. Only the desktop page trims.
- A successful decode still depends on the chain id. The Base sample is not an Ethereum transaction.
- Hash errors follow the CLI exit rule: the process prints the message and exits 0. Commander exit 1 is reserved for a missing hash or a bad option.
- `decodeTransaction` does not throw for these failures. Check `success` and `error`.
