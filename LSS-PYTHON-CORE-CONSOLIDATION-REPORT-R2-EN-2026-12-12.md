# Lunar Core — Python dependency reduction (R2)

**To:** Ratler, esselfe, dagbrown  
**Date:** 2026-12-12  
**Status:** Proposal — static review

## 1. Immediate proposal

Move `python-six` 1.17.0 and `python-build` 1.6.0 from `core/python` to `other/python`. Neither has a declared mandatory or optional consumer in the reviewed Core tree.

This reduces `core/python` from eight to six modules (25%), without adding any Python modules to Core. Core must remain self-contained. No version updates or changes to the remaining Core recipes are proposed in this step.

## 2. Remaining Core modules

| Module | Required directly by |
|---|---|
| python | glibc, ninja, ca-certificates, dbus, qemu-guest-agent and Python modules |
| python-setuptools | meson, python-markupsafe (after moving Six) |
| python-markupsafe | python-jinja2 |
| python-jinja2 | systemd |
| python-pefile | systemd |
| python-pyelftools | systemd |

## 3. Further reduction

- **systemd 262.2:** review whether the `ukify` and `systemd-boot` features can be separated from the base build. If the exact build requirements permit it and the required boot functionality is preserved, move `python-pefile` and `python-pyelftools` to `other`. This would leave four modules in `core/python` (50% reduction from the current eight).
- **Meson 1.12.1:** six direct mandatory consumers (`inih`, `glib-2`, `zstd`, `systemd`, `dbus`, `iputils`); 24 direct or transitive consumers in the declared dependency graph. Retain Meson for now.
- **Python interpreter:** review alternative build paths for Ninja and the other direct consumers. Currently 34 Core modules depend directly or transitively on Python through declared mandatory dependencies, including Six.

The long-term objective is to build the ISO without Python. Removing Python from the ISO payload and eliminating Python from the build environment are separate objectives.

## 4. Acceptance criteria

Before moving the two modules, verify ISO package lists, implicit dependencies in Lunar build helpers and the remaining `other` consumers. Qualify a clean Core-only build and ISO build/boot without either module installed. Modernize `python-build` in `other` separately: its current recipe uses `ensurepip` and `pip3 install build` instead of building the checksum-verified source.

**Basis:** supplied `core.tar.gz`, 172 modules; archived master ref `2b7ea5c07fe49c64304389f66a8db89f1d9f610a`. No ZLOCAL recipes used. Static analysis only; no relocation or ISO qualification performed. R2 replaces the Core placement proposal in R1.1.
