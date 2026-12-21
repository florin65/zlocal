# Lunar 68 — Four proposed patches

Hi Ratler,

Please consider these small changes for Lunar 68. No Moonbase changes are required.

1. **`lunar(8)` — cleanup and updates.** The manual understates what `prune` removes and says `renew` skips automatic maintenance. Document cache and log retention, rollback implications, and how `AUTOFIX` and `AUTOPRUNE` affect updates.
2. **`default_meson_build()` — Python bytecode.** Meson can leave untracked `.pyc` files when importing installed Python modules. Set `PYTHONDONTWRITEBYTECODE=1` locally in the helper.
3. **`run_build()` — other build paths.** Custom builds can trigger the same writes. Export the setting in the build subshell. This also covers Meson calls through that subshell.
4. **`lvu alien` — false positives.** Account for equivalent `lib64` and `lib` paths when comparing installed files. On Lunar 68, the patch removed exactly 836 false positives and added no entries.

Five targeted rebuilds in earlier testing produced no new untracked bytecode. The installed Lunar 68 copies of `build.lunar` and `lvu` match the patched sources.

Thanks,  
Florin
