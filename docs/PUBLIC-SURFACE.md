# ESSTR

ESSTR provides `trim`, `trimLeft`/`trimStart`, `trimRight`/`trimEnd` for Adobe ExtendScript (ES3). It matches modern JavaScript trim semantics (WhiteSpace + LineTerminator + U+FEFF) while preserving values that older regex shims corrupt (U+180E, U+0085, U+200B, NUL, lone surrogates). Interior whitespace is always kept.

## Trim behavior and whitespace
- Strips leading and/or trailing whitespace using `charCodeAt` (safe for NUL).
- **Kept**: U+180E (Mongolian vowel separator), U+0085 (NEL), U+200B (ZWSP), U+0000, lone surrogates.
- **Stripped**: space, tab, LF, CR, VT, FF, NBSP, U+1680, U+2000–U+200A, U+2028, U+2029, U+202F, U+205F, U+3000, U+FEFF.
- Returns the original string reference when no trimming occurs (common case).
- `null` or `undefined` throw `TypeError`; other values are coerced with `String()`.

## Lanes
1. **Native** (`ESSTRTrim.dll` via ExternalObject): used for strings ≥ 257 characters that contain no NUL or surrogates when the gate is enabled.
2. **ESCHARS fallback**: used for long strings with relevant edge whitespace when the native lane is unavailable.
3. **Pure JS scanner** (default): memoized LRU (8 entries, max 256 chars) + inlined frequency-ordered checks. Always the semantic authority and fallback.

The accelerator is optional; all paths produce identical results.

## Commands
- `npm run build` – produces all JS/JSX bundles
- `npm run native-build` – builds `ESSTRTrim.dll`
- `npm run build:accel` – produces accelerated ESPACK bundle
- `npm test` – vectors + differential vs Node natives
- `npm run fuzz` – 200 k seeded differential iterations
- `npm run benchmark` – live timing in Illustrator
- `npm run live-verify` – runs vectors inside the real engine
- `npm run verify` – full gate (typecheck, build, test, fuzz, static check)

## Exports (ESSTR facade)
```js
ESSTR.trim(s)
ESSTR.trimLeft(s) / ESSTR.trimStart(s)
ESSTR.trimRight(s) / ESSTR.trimEnd(s)
ESSTR.clearMemo()
ESSTR.capabilities([scope])
ESSTR.install({ forceReplace?: boolean })
ESSTR.benchmark([n], [iterations])
ESSTR.enableNativeGate(options?)
ESSTR.disableNativeGate()
ESSTR.nativeGateStatus()
ESSTR.enableEschars()
ESSTR.disableEschars()
ESSTR.escharsStatus()
ESSTR.useEspack() // accel builds only
```

Runtime-only bundle (`vendor-esstr-runtime.js`) exports the five trim methods + `clearMemo`.

## Formats
- `ESSTR.jsx` – facade (no auto-install)
- `vendor-esstr.js` – facade + gap-fill footer (installs on `String.prototype` when missing)
- `ESSTR.accel.jsx` / `.min.jsx` – self-contained ESPACK v2 bundle with native payload
- `esstr-core.esm.mjs` – Node/ESM build for tests

## Errors
- `TypeError` when `trim` (or alias) is called on `null` or `undefined`.
- Native lane returns `ESABI_ERR_BAD_ARGUMENTS` (20) for bad arguments; allocation failure returns 10003.
- All other errors fall back to the JS scanner.

## Limits
- Memo: 8 entries, strings ≤ 256 characters.
- Native / ESCHARS threshold: 257 characters.
- Benchmark defaults: 64-character strings, 9 iterations.
- Fuzz: 200 000 iterations (seed 31337 by default).