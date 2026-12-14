# space-studio-core

Shared production engine (Vendored Release Snapshot) for space-history documentary YouTube channels (`Raumzeugen` DE, `Spaceflight Archive` EN, and future channels).

## Architecture (Final v7.0)
- **No git submodules**: synced into each channel repo via `scripts/core_sync.py --from <core> --to <tag> --target <channel> --link-runtime`, recording SHA-256 verification in `core/.core-manifest.json`.
- **Shared Runtime (`~/.space-studio/`)**:
  - `~/.space-studio/locks/heavy.lock` (symlink-compatible with `~/.raumzeugen/heavy.lock`)
  - `~/.space-studio/locks/asset_lib.lock`
  - `~/.space-studio/runtime/.venv`
  - `~/.space-studio/runtime/nm_<package-lock-hash>`
- **Profile Contract (`studio-profile.yaml` + `profile/`)**: deep-merged over `config.defaults.yaml` via `scripts/rz.py` central resolver.
- **DE → EN Adaptation (`scripts/adaptation/`)**: `handoff_pack_export.py` (100% read-only on DE), `import_pack.py` (`[BEAT_XX]` + `oton.lang`), `edl_auto_remap.py` (4 visual-rhythm locks + Post-Trim Gate).
