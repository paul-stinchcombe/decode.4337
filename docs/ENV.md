# Environment files

Each command reads a different file. A variable set in the wrong one is invisible to the command you are running.

Checked with `dotenv` 16.6.1 (the CLI) and `electron-builder` 25.1.8 (the packager, which parses with that same `dotenv` and then expands with `dotenv-expand` 11.0.7). Both are the versions locked in `pnpm-lock.yaml`.

| File | Read by | Gitignored |
|------|---------|------------|
| `.env` | CLI (`src/cli.ts` calls `dotenv.config()`) | Yes |
| `.env.local`, `.env.*.local` | Nothing in this repo | Yes |
| `.env.notarize` | Nothing until a shell sources it | Yes |
| `build-env.sh` | `./dist-mac.sh` via `source` | Yes |
| `electron-builder.env` | `electron-builder` CLI (`pnpm run pack`, `pnpm run dist`) | **No** |

Paths are the current working directory, not the directory that contains `package.json`. `./dist-mac.sh` changes to its own directory first, so a run of that script uses the repo root.

## CLI `.env`

`pnpm start` and `node dist/cli.js` both execute `dotenv.config()` with no options before decoding. The desktop app does not.

Measured with dotenv 16.6.1:

| Input | Result |
|-------|--------|
| `.env` contains `BASE_RPC_URL=https://example.test` | The CLI process sees that URL |
| The same file also contains `OTHER=${BASE_RPC_URL}/rpc` | `OTHER` stays the literal text `${BASE_RPC_URL}/rpc` |
| `.env.local` sets the same names | Ignored. Only `.env` is opened |
| The shell already has `BASE_RPC_URL` | The shell value stays. The file does not replace it |
| A line `export EXPORT_KEY=exported-value` | `EXPORT_KEY` is set. The `export` prefix is optional |
| A line that is only `# comment` | Ignored |
| No `.env` file | `config()` returns `error.code` `ENOENT` and an empty `parsed` object. `src/cli.ts` ignores the return value, so startup stays quiet |

Unquoted values are trimmed (`OTHER=  https://trimmed.example  ` becomes `https://trimmed.example`). A quoted value keeps the spaces inside the quotes (`"  https://quoted.example  "` stays padded).

The CLI forwards one name, and only for one chain. `src/cli.ts` passes `process.env.BASE_RPC_URL` when the parsed chain id is `8453`. Every other name in `.env` is loaded into the process and then unused. Other chain ids pass no RPC URL. The hosts that are used instead are listed in the decoder (`createClient` in `src/decode.ts`).

## Packager `electron-builder.env`

`package.json` scripts `pack` and `dist` run the `electron-builder` bin. That bin is `cli.js`, which loads `out/cli/cli.js`. Before the build, that CLI calls `loadEnv` on `path.join(process.cwd(), "electron-builder.env")` (`app-builder-lib` 25.1.8).

| Input | Result |
|-------|--------|
| File missing | `loadEnv` returns `null`. No log line. A `.env` sitting next to it is not opened |
| File present | The packager logs `injecting environment` with that path, then continues |
| `APPLE_TEAM_ID=${APPLE_ID}` and `APPLE_ID=id@example.test` in the file | `APPLE_TEAM_ID` becomes `id@example.test` |
| `CSC_LINK=$HOME/cert.p12` while `HOME` is already `/home/ubuntu` | `CSC_LINK` becomes `/home/ubuntu/cert.p12` |
| `NESTED=${APPLE_TEAM_ID}/x` when `APPLE_TEAM_ID` is itself `${APPLE_ID}` | `NESTED` becomes `id@example.test/x` |
| `MISSING_REF=$NOT_A_REAL_VAR` and that name is unset | `MISSING_REF` is set to an empty string |
| The shell already has `PRESET` | The shell value stays |
| `export EXPORT_KEY=exported-value` | Same as a line without `export` |

An empty expanded value is still present in the environment. A later “is this variable unset?” check sees it as set.

This filename is not in `.gitignore`. A copy that holds `CSC_LINK` or an Apple password can be committed by accident. Prefer `build-env.sh` or `.env.notarize` for secrets. Both of those names are gitignored.

## Names the packager reads

`package.json` sets `build.mac.notarize` to `true`. The mac packager in app-builder-lib 25.1.8 looks at the environment only. It does not read `.env`.

Signing:

| Platform | Certificate | Password |
|----------|-------------|----------|
| Mac | `CSC_LINK` | `CSC_KEY_PASSWORD` |
| Windows | `WIN_CSC_LINK`, then `CSC_LINK` | `WIN_CSC_KEY_PASSWORD`, then `CSC_KEY_PASSWORD` |

Notarization, first match wins:

| If these are set | What is sent to `notarytool` |
|------------------|------------------------------|
| `APPLE_ID` or `APPLE_APP_SPECIFIC_PASSWORD` | All three of `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, and `APPLE_TEAM_ID` are required |
| `APPLE_API_KEY`, `APPLE_API_KEY_ID`, or `APPLE_API_ISSUER` | All three are required |
| `APPLE_KEYCHAIN_PROFILE` | That profile, plus `APPLE_KEYCHAIN` when it is set |

When none of those groups are set, `getNotarizeOptions` returns no options and the packager skips notarization. The warning reason in this version is `` `notarize` options were unable to be generated ``.

Certificate creation and the Apple account steps are in [NOTARIZE-MAC.md](./NOTARIZE-MAC.md).

## `dist-mac.sh` and `.env.notarize`

`dist-mac.sh` is:

```bash
set -e
cd "$(dirname "$0")"
source ./build-env.sh
pnpm run dist
```

There is no `set -a`. A child process sees only names that are exported.

Measured with bash:

| `build-env.sh` contents | Value seen by a child of the script |
|-------------------------|--------------------------------------|
| `APPLE_ID=plain` | Unset |
| `export CSC_LINK=exported` | `exported` |

The parent shell still has the unexported `APPLE_ID`. `pnpm` does not.

Because exported names are already in the environment, `electron-builder.env` does not replace them on that same run.

[NOTARIZE-MAC.md](./NOTARIZE-MAC.md) uses a different pattern for `.env.notarize`: `set -a && source .env.notarize && set +a`. With `set -a`, plain `KEY=value` lines are exported. Measured the same way: both `APPLE_ID` and `CSC_LINK` reached the child. That snippet is a manual step. `dist-mac.sh` does not source `.env.notarize`.

## Desktop app

`src/electron-main.ts` does not call `dotenv` and does not read `electron-builder.env`. `pnpm run app` runs `electron .` after the TypeScript build. RPC for that window is the decoder’s built-in host list, including the hardcoded Base URL `https://mainnet.base.org`.

## Constraints

- Put `BASE_RPC_URL` in `.env` or in the shell for CLI Base decodes. Putting it in `electron-builder.env` does not change `pnpm start`.
- Put `CSC_*` and `APPLE_*` in the shell, in an exported `build-env.sh`, or in a sourced `.env.notarize`. Putting them in `.env` does not change `pnpm run dist`.
- `electron-builder.env` does expand `$VAR` and `${VAR}`. `.env` does not.
- A name that is already set wins over both files.
- `.env.local` is gitignored and unread. Use `.env` for the CLI.
