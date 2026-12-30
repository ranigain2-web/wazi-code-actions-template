# 04 — The CLI patch, precisely

## The problem

The official Wazi Code 3.0.0 Linux tarball ships `resources/opencode-cli`
as a Bun-compiled binary that — despite being the Linux build — embeds five
absolute **Windows build-machine paths** (`C:\Users\diyon\Downloads\
focuscode-main\...\.bun\...`) in **two** storage forms:

1. **JS string literals** — backslash-escaped (`"C:\\Users\\..."`)
2. **Bun module-table entries** — raw single-backslash bytes, length-prefixed

On Linux, `createRequire(filename)` rejects the Windows path
(`ERR_INVALID_ARG_VALUE`) and both `opencode-cli serve` and `run` die at
startup. Without the patch, the app stages an engine that cannot even boot.

## The fix

`wazi_patch_cli.py <cli-binary> <shim-base-dir>` rewrites both forms of all
five paths to POSIX paths under the shim base:

- **Byte-length-preserving**: every replacement keeps the exact byte length
  of the original (in-place binary patch; Bun's length-prefixed table stays
  consistent).
- **Padding trick**: the extra bytes are `/` characters inserted right
  after the shim base — POSIX collapses repeated slashes, so
  `/wazi/shim////////npmcli/...` is still the valid intended path.
- **Both forms**: the same suffix is searched twice — raw bytes
  (module table) and double-escaped (JS literals) — 5 paths × 2 forms =
  10 replacements on the pristine binary.
- **Verifies itself**: refuses to write unless a final scan finds **zero**
  `focuscode-main` bytes left; exits 0 with "already patched" on a clean
  binary. Idempotent.
- **Unit-tested**: `test_wazi_patch_cli.py` builds a synthetic binary with
  both storage forms, patches, and asserts all 10 replacements, exact file
  length, zero residue, correct shim base, and second-run no-op. Run it with:
  ```
  python3 .github/scripts/test_wazi_patch_cli.py
  ```

## The shims

The patched paths must *resolve*. `install_wazi_cli.sh` lays out:

```
$WAZI_HOME/shim/
  npmcli/run-script/lib/         @npmcli/run-script   (empty POSIX shim dirs)
  npmcli/arborist/lib/            @npmcli/arborist
  wfa/index.js                    write-file-atomic
  effect/platform-node/http.js    @effect/platform-node
  photon-node/photon_rs_bg.wasm   photon (WASM must be a real file)
```

The four JS-package shims are just directories (the engine resolves paths,
then may or may not require them); photon genuinely needs its
`.wasm` next to the resolved path, fetched once from
`npm pack @silvia-odwyer/photon-node@0.3.4`. If that fetch fails the
install only warns — image tooling degrades, text lanes are unaffected.

## The stage-copy gotcha

The app stages its own copy of the CLI to
`~/.config/ai.wazicode.desktop/cli/3.0.0-x64/opencode-cli` and launches it.
That staged copy must be the **patched** binary, so `start_wazi_app.sh`
copies the patched CLI there *before* launching the app — otherwise the app
can stage the pristine binary and the engine dies on first boot. This is the
single most important ordering rule in the lifecycle; both scripts honor it
automatically.

## Version pinning

- Tarball URL + SHA256 are pinned in `install_wazi_cli.sh`
  (`WAZI_TARBALL_URL` / `WAZI_SHA256` overrides exist).
- The install ends with a hard gate: `~/.local/bin/opencode --version` must
  print `v3.0.0`, else the job fails — no silent substitution by some other
  `opencode` on the image PATH.
- `start_wazi_app.sh` likewise prefers `~/.local/bin/opencode` over anything
  the image puts on PATH.
- The patcher's `TARGETS` map (exact package+version strings) is specific to
  the 3.0.0 build. Bumping versions means re-deriving the map — the patcher
  prints `remaining focuscode-main: N` and refuses partial writes, so a
  mismatch fails loudly, never corruptly.
- The cache key `wazi-app-3.0.0-v1` contains the version; bump it in all
  workflows whenever the pin changes.
