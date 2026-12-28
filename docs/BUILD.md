# Build output

`pnpm run build` compiles TypeScript into `dist/` and copies the desktop HTML plus the artifact JSON. The script adds and overwrites files. It does not delete outputs whose sources are gone. A later `pnpm run verify-abi`, `node dist/cli.js`, `electron .`, or `pnpm run dist` can still load those leftovers.

Verified on 2026-12-28 against `package.json`, `tsconfig.json`, `scripts/verify-abi.js`, `src/artifacts.ts`, TypeScript 5.9.3, and copyfiles 2.4.1.

## What the script runs

```bash
tsc && copyfiles -f src/index.html dist && copyfiles "artifacts/**/*.json" dist
```

The three steps run in order. If `tsc` exits non-zero, neither copy runs. On 2026-12-28 a syntax error in a temporary `src/stale-leftover.ts` made `pnpm run build` exit 2, and a marker added to `src/index.html` did not appear in `dist/index.html`.

| Step | Tool | Result |
|------|------|--------|
| Compile | `tsc` | `.js` for each compiled `.ts` file under `src/` that emits JavaScript |
| Copy UI | copyfiles 2.4.1 with `-f` | `src/index.html` → `dist/index.html` |
| Copy ABIs | copyfiles 2.4.1, no `-f` | `artifacts/**/*.json` → `dist/artifacts/**/*.json` |

`-f` flattens the HTML copy. Without it, the same copyfiles call writes `dist/src/index.html`. Electron loads `dist/index.html` (`src/electron-main.ts`), so the flatten flag is required for the desktop app.

The artifact copy keeps the `artifacts/` prefix. `*.dbg.json` files match `artifacts/**/*.json` and are copied. `findArtifactJsonFiles` in `src/artifacts.ts` skips names that end in `.dbg.json`, so those debug files are on disk and unused by the ABI merge.

## Compiler settings

`tsconfig.json` sets `rootDir` to `./src`, `outDir` to `./dist`, `module` to `CommonJS`, `target` to `ESNext`, and `strict` to `true`. There is no `include` list, so `tsc` compiles every `.ts` file under `src/`. `sourceMap` and `declaration` are unset.

A clean build on 2026-12-28 emitted:

- `dist/artifacts.js`, `dist/cli.js`, `dist/decode.js`, `dist/electron-main.js`, `dist/preload.js`
- `dist/index.html` (byte-identical to `src/index.html`)
- 17 JSON files under `dist/artifacts/` (9 artifact files, including `package.json`, and 8 `*.dbg.json`)

It did not emit `.map` files, `.d.ts` files, or `dist/global.js`. `src/global.d.ts` is in the compile (`tsc --showConfig` lists it) and produces no JavaScript.

`dist/` is gitignored.

## Which command needs `dist/`

| Command | Needs `dist/` from a build? | Artifacts directory used |
|---------|-----------------------------|--------------------------|
| `pnpm start` | No. `ts-node` runs `src/cli.ts`. | Repository `artifacts/` |
| `pnpm run verify-abi` | Yes. The script exits 1 with `Run "pnpm run build" first so dist/artifacts.js exists.` when that file is missing. An older `dist/` is enough for the check to start. | First existing candidate from `dist/artifacts.js` (see below) |
| `node dist/cli.js` | Yes. An older `dist/` is enough to start. | Same as `verify-abi` |
| `pnpm run app` | The script rebuilds first: `pnpm run build && electron .`. | Same as `verify-abi` while `dist/artifacts/` exists |
| `electron .` | Yes. This command does not compile. | Same |
| `pnpm run pack` / `pnpm run dist` | Yes. Neither script runs `build`. electron-builder packs `dist/**/*` and `artifacts/**/*`. | Packaged app search order in `getArtifactsDir()` |

`getArtifactsDir()` returns the first directory that exists:

1. `__dirname/artifacts`
2. `__dirname/../artifacts`
3. Electron `app.getAppPath()/dist/artifacts`, then `app.getAppPath()/artifacts`
4. `process.cwd()/artifacts`

After `pnpm run build`, `require('./dist/artifacts.js')` resolved `__dirname/artifacts` to `dist/artifacts` and `getMergedAbi()` returned 104 functions. `pnpm start` loads `src/artifacts.ts`, skips the missing `src/artifacts`, and reads the repository `artifacts/` tree.

If `dist/artifacts/` is removed and `dist/artifacts.js` remains, the compiled loader falls through to the repository `artifacts/` directory. On 2026-12-28 that fallback still returned 104 functions, and `pnpm run verify-abi` passed.

## Leftover files

`tsc` writes the current compile. It does not remove a `.js` file whose `.ts` source was deleted. copyfiles overwrites files it copies and leaves every other file in `dist/` in place.

Measured on 2026-12-28:

| Change | After the next `pnpm run build` |
|--------|----------------------------------|
| Add `artifacts/STALE_TEST.sol/STALE_TEST.json` with function `staleProbe` | `dist/artifacts/STALE_TEST.sol/STALE_TEST.json` exists. Compiled `getMergedAbi()` returns 105 functions and includes `staleProbe`. |
| Delete that source directory and rebuild | The source directory is gone. The `dist/` copy remains. Compiled `getMergedAbi()` still returns 105 and still includes `staleProbe`. `pnpm start` / `src/artifacts.ts` returns 104 and does not include `staleProbe`. |
| `pnpm run verify-abi` after that rebuild | Passes: `Merged ABI has 105 functions (>= 100).` The verifier loads `dist/artifacts.js`, which prefers the leftover `dist/artifacts/` tree. |
| Add `src/stale-leftover.ts`, build, delete the `.ts`, build again | `dist/stale-leftover.js` remains. |
| Write `dist/artifacts/EXTRA_LEFTOVER.json` with no matching source, then rebuild | The extra file remains. |
| Edit `src/index.html`, rebuild, restore the original HTML, rebuild | `dist/index.html` matches the current source after each rebuild. Overwrite works. Deletion of an old path does not. |

`pnpm run pack` and `pnpm run dist` include `dist/**/*`, so a leftover file under `dist/` is packaged until `dist/` is removed.

## Clean rebuild

Remove `dist/` and build again:

```bash
rm -rf dist
pnpm run build
pnpm run verify-abi
```

On 2026-12-28 that sequence dropped the leftover JSON and leftover `.js`, and `verify-abi` reported 104 functions again.

Use the same clean when `pnpm start` and `node dist/cli.js` disagree about a function, or when verbose output from the compiled CLI or desktop app still shows an artifact directory under `dist/artifacts` after the repository `artifacts/` tree changed.

## Constraints

- `pnpm run build` is additive. Deleting or renaming a source file does not remove the previous `dist/` output.
- While `dist/artifacts/` exists, compiled entry points read that copy, not the repository `artifacts/` tree.
- `pnpm run verify-abi` checks `dist/artifacts.js` and then whatever directory `getArtifactsDir()` returns. A leftover artifact can keep the function count at or above 100 after the source JSON is gone.
- `pnpm run app` rebuilds first. `electron .`, `pnpm run pack`, and `pnpm run dist` use whatever is already in `dist/`.
- A failed `tsc` leaves the previous `dist/index.html` and `dist/artifacts/` unchanged, because the copy steps do not run.
- `*.dbg.json` files are copied into `dist/artifacts/` and ignored by the ABI walker.
