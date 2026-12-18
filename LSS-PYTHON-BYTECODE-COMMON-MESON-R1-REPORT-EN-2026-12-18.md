# Preventing untracked Python bytecode during Lunar Meson builds

**LSS / Lunar Linux — 18 December 2026**  
**Proposed change:** one line in `lunar/libs/build.lunar`  
**Status:** tested on Lunar 66; ready for maintainer review

## Problem

When a Python-based build tool runs with permission to write into the system Python installation, imports may create new `__pycache__/*.pyc` files alongside already installed modules. In Lunar's default Meson build sequence, configuration and compilation take place before `prepare_install`, which enables installation tracking. Bytecode created incidentally at this point can therefore remain on the filesystem without an installation receipt or inclusion in the owning package's binary archive.

On one Lunar 66 system (Python 3.14.11, Meson 1.12.1), an inventory of `/usr/lib/python3.14` found:

| Files | Present | Tracked | Untracked |
|---|---:|---:|---:|
| Python bytecode | 9,031 | 8,823 | 208 |
| Native Python extensions | 160 | 160 | 0 |

Of the 208 untracked bytecode files, 173 corresponded to sources owned by Meson. The Meson installation receipt and binary archive each contained 243 Python source files and no bytecode. This does not imply that all 208 files were created by Meson or during a build.

## Recommended change

In `default_meson_build()`, immediately before `default_meson_config`, add:

```bash
local -x PYTHONDONTWRITEBYTECODE=1
```

This uses Python's existing [import-time bytecode control](https://docs.python.org/3.14/using/cmdline.html#envvar-PYTHONDONTWRITEBYTECODE), already used in Lunar's default Python 2 and Python 3 build helpers. The Bash declaration exports the variable to child processes for the lifetime of the Meson helper and restores its previous state on return.

It covers Meson configuration, Ninja compilation, and the installation sequence without changing their order or Lunar's tracking mechanism. It suppresses incidental bytecode writes on import, not explicit bytecode compilation such as Meson's Python installation step. No individual Moonbase module changes, additional dependencies, or cleanup hooks are required.

## Validation

| Test | Result |
|---|---|
| Clean private copies of Meson: normal vs. protected setup | 103 vs. 0 incidental bytecode files |
| Explicit bytecode compilation with the variable set | PASS |
| Real `lin -c python-pygobject` upgrade, 3.58.0 → 3.58.2, with variable supplied externally | PASS; no new untracked bytecode |
| Real rebuild of 3.58.2 using the patched helper, without externally supplying the variable | PASS |
| Variable observed in Meson setup and install processes | PASS, value 1 in both |
| PyGObject payload: expected / logged / archived / matching on disk | 26 / 26 / 26 / 26 |
| Runtime imports of gi, GLib and GObject as a regular user | PASS |
| Untracked bytecode before and after the patched-helper rebuild | 208 → 208; no new untracked paths |

The patched helper was tested through a private mount namespace: the real module was rebuilt, while the original installed Lunar helper remained unchanged. The namespace is a test technique, not part of the proposed solution.

An initial ownership check incorrectly assumed that the entire `gi` directory belonged to PyGObject. The eight additional bytecode files were subsequently verified against Lunar receipts: one owned by at-spi2-core, one by gexiv2, and six by gst-python. All 34 files in that directory were accounted for, with no unresolved ownership.

## Scope and application

This is a preventive, narrowly scoped change for consumers of `default_meson_build()`. It does not clean existing untracked files, cover builds that bypass the helper, or control Python processes that ignore environment variables (for example, with `-E` or `-I`). Other build mechanisms and broader Moonbase regression testing remain outside this qualification.

The attached Git patch changes only `libs/build.lunar`, the shared library installed at `/var/lib/lunar/functions/build.lunar` in the [Lunar repository layout](https://github.com/lunar-linux/lunar). It was generated against the exact Lunar 66 installed source captured during inspection; the upstream release archive was not independently recovered. Application, reverse application, and Bash syntax checks passed against that captured source.

From the Lunar repository root:

```sh
git apply --check LSS-PYTHON-BYTECODE-COMMON-MESON-R1.patch
git apply LSS-PYTHON-BYTECODE-COMMON-MESON-R1.patch
bash -n libs/build.lunar
```

**Recommendation:** review and adopt the single-line change; keep any cleanup or other build-system changes separate.

## Evidence

Raw journals from 17–18 December 2026 are available on request:

- `LSS-PYTHON-UNTRACKED-INVENTORY-R1.LQXXYQ.log`
- `LSS-PYTHON-BYTECODE-MESON-R1.a4R1p6.log`
- `LSS-PYTHON-BYTECODE-LIN-R1-FIX1.IPrn21.log`
- `LSS-PYTHON-BYTECODE-COMMON-MESON-R1.W0C6iL.log`
- `LSS-PYTHON-BYTECODE-COMMON-MESON-OWNERSHIP-R1.dsvYNc.log`

Exact tested source SHA-256:

- Original: `3a24f6e1e203041d0f57653d62e6096c9bc0980bdf283d0b194d7d36bc1238ce`
- Candidate: `b4914b6db1ffc53a163b94fea1e11fab5ce6a329c51448542d48dbea9df46729`
