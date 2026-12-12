# Lunar Linux — Python infrastructure consolidation and `core` organization

**To:** Ratler, esselfe, dagbrown  
**From:** Florin  
**Date:** 12 December 2026  
**Status:** Technical report and proposal for discussion; functional validation on a personal Lunar installation, no official Moonbase changes.

## 1. Objective and scope

I propose modernizing Lunar Linux's Python infrastructure with two complementary objectives:

- use current upstream build and installation mechanisms while keeping Lunar responsible for dependencies and installed files;
- keep in `core` the modules required to build and install the base system, rather than turning `core` into a general collection of Python modules.

This first intervention covers 14 modules: the Python interpreter, seven bootstrap/packaging modules, and six Python modules associated with the previous `core` organization. It is not a complete audit of Python modules in Moonbase. Subsequent corrections to other modules and modernization of Lunar Core helpers are outside the scope of this proposal.

**Published local recipes:** [florin65/zlocal](https://github.com/florin65/zlocal). The author identifies this repository as the location of the new ZLOCAL modules; its contents and commit could not be independently verified when preparing this report. The table below reflects the qualified Lunar inventory, not an inventory of the GitHub repository.

## 2. Initial situation and outcome

In the earlier working inventory, `core/python` contained eight modules: `python`, `python-build`, `python-setuptools`, `python-six`, `python-markupsafe`, `python-jinja2`, `python-pefile`, and `python-pyelftools`. This is a historical reference from the analysis, not a newly verified inventory of the latest Moonbase revision.

The issues addressed were an incomplete or inconsistent Python bootstrap chain on the personal installation, legacy `setup.py build/install` mechanisms, default build isolation, direct installation after `prepare_install`, and repeated dependency declarations. An initial audit reported Python 3.14.10, Setuptools 75.3.0 with a failed import, missing `build`, `flit_core`, and `pyproject_hooks`, and unavailable Packaging metadata.

I first restored the interpreter and the infrastructure required to build wheels, then modernized the six P3 modules. The experimental recipes were qualified on the personal Lunar installation using modules from `other/python` and the `ZLOCAL_OVERRIDES` mechanism.

| Lunar module | Qualified version | Active recipe at inventory | Role |
|---|---|---|---|
| `python` | 3.14.11 | zlocal | Interpreter and standard library |
| `python-flit-core` | 4.2.0 | other/python | Bootstrap backend |
| `python-installer` | 1.1.0 | other/python | Wheel installation |
| `python-pyproject-hooks` | 1.3.3 | other/python | Interface to PEP 517 backends |
| `python-packaging` | 26.3 | other/python | Metadata and requirement interpretation |
| `python-build` | 1.6.1 | zlocal | PEP 517 frontend |
| `python-wheel` | 0.48.0 | zlocal | Wheel utility |
| `python-pip` | 26.3.1 | other/python | Python installation utility |
| `python-setuptools` | 84.2.1 | zlocal | Python and native-extension backend |
| `python-six` | 1.17.0 | zlocal | Python 2/3 compatibility |
| `python-markupsafe` | 3.0.4 | zlocal | HTML/XML escaping, including a C extension |
| `python-jinja2` | 3.1.6 | zlocal | Template engine |
| `python-pefile` | 2024.8.26 | zlocal | PE format parsing |
| `python-pyelftools` | 0.33 | zlocal | ELF/DWARF parsing |

All 14 modules passed the applicable import, version and/or functional checks. The complete upstream test suites were not run.

## 3. Proposed build mechanism

The principle is to let Lunar manage dependencies through `DEPENDS`, sources through `DETAILS`, and installation through `BUILD` and `prepare_install`.

For ordinary modules with a PEP 517 backend, I propose the following pattern, already used in the personal qualification:

```bash
export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&

wheel_dir=$(mktemp -d "$PWD/.lss-wheel.XXXXXX") &&
stage=$(mktemp -d "$PWD/.lss-stage.XXXXXX") &&
python3 -m build --wheel --no-isolation --outdir "$wheel_dir" &&
test -f "$wheel_dir"/*.whl &&
python3 -m installer --validate-record=all \
    --destdir="$stage" "$wheel_dir"/*.whl &&

test -d "$stage/usr" &&
prepare_install &&
cp -rfv --preserve=mode,ownership --remove-destination \
    "$stage"/usr/* /usr/
```

This is a reference pattern, not a universal helper. Module-specific checks should be retained, such as the presence of the `_speedups` extension in MarkupSafe. Lunar already starts `BUILD` in `$SOURCE_DIRECTORY`; a redundant `cd` is unnecessary.

Benefits:

- `--no-isolation` uses build infrastructure installed and managed by Lunar instead of relying on automatic backend installation through pip;
- the wheel is built and installed in staging before `prepare_install`, and `installer` validates RECORD entries;
- build or staging failures do not trigger `prepare_install`;
- installation proceeds through Lunar mechanisms, not through `pip install` into the system.

Staging is not a fully atomic transaction and does not guarantee rollback after `prepare_install`. Likewise, `--no-isolation` is not a general network-access restriction for backends. These distinctions matter.

### 3.1. Necessary bootstrap exceptions

We cannot use `python-build` to build all of its own prerequisites on a system where it is not yet installed.

| Module(s) | Qualified mechanism |
|---|---|
| `python` | Native CPython build, DESTDIR staging, without ensurepip |
| `python-flit-core` | In-tree `flit_core.wheel` and `bootstrap_install.py` |
| `python-installer` | Flit, followed by installer from its own `src` tree |
| `python-packaging`, `python-pyproject-hooks`, `python-build` | Already installed Flit and installer |
| Remaining eight modules | PEP 517 through `python-build` and `python-installer` |

For Jinja2 3.1.6, the build requirement `flit_core<4` was narrowly adjusted to `flit_core<5` for Flit 4.2.0. The modification checks for the exact original requirement and retains dependency checking. Rendering and MarkupSafe integration passed validation; the adjustment remains a local change, not an accepted upstream change.

## 4. Lunar dependency graph

The following are the mandatory internal dependencies in the consolidated personal recipes, after removing redundant `python-installer` declarations from `python-wheel` and `python-pip`. Arrows indicate the order prerequisite → dependent module.

```text
python
  |
  v
python-flit-core
  |
  v
python-installer
  |
  +-------------------+
  v                   v
python-packaging   python-pyproject-hooks
  |                   |
  +---------+---------+
            v
       python-build
            |
            +----------------> python-wheel
            +----------------> python-pip
            v
      python-setuptools
            |
            +----------------> python-six
            +----------------> python-pefile
            +----------------> python-pyelftools
            v
      python-markupsafe
            |
            v
       python-jinja2
```

An example of simplifying `DEPENDS`:

```bash
# python-wheel / python-pip — before
depends python-build
depends python-installer

# after
depends python-build
```

In the qualified configuration, `python-build` depends on `python-packaging` and `python-pyproject-hooks`, both of which depend on `python-installer`. Removing the two declarations changes neither the mandatory transitive dependencies nor the build order. The reduction applies to this graph; dependencies must be reviewed again if the bootstrap recipes change.

| Indicator within the 14-module scope | P4.1 inventory | After confirmed corrections |
|---|---:|---:|
| Modules | 14 | 14 |
| Declared mandatory internal dependencies | 16 | 14 |
| Redundant internal declarations | 2 | 0 |
| Mandatory internal dependency cycles | 0 | 0 |
| Build-order levels | 8 | 8 |

External and optional CPython dependencies are excluded from the internal edge count. This graph does not represent the whole Moonbase. In particular, build dependencies must not be confused with upstream runtime dependencies; Lunar expresses them through `DEPENDS` in the tested configuration.

## 5. Proposal for `core` and `other`

I recommend basing the choice on the actual ISO creation and base-system installation process. A module's current presence in `core` does not by itself establish that it belongs there; at the same time, moving a module must not break the build chain of other `core` modules.

### Option A — Reduced `core` (recommended for investigation first)

Provisionally retain the seven historical base modules and move `python-build` to `other/python`, where most of the packaging infrastructure already resides. Do not introduce `python-wheel` or `python-pip` into `core`.

This option assumes that ISO/bootstrap can use mandatory recipes from `other/python`. It is not a build-self-contained `core`: Setuptools requires Build, and Build requires the Flit/Installer/Packaging/Pyproject Hooks chain. Moving modules to `other` reduces the `core` inventory but does not automatically remove those modules from the dependency closure or the ISO.

### Option B — Self-contained Python build chain in `core` (conservative alternative)

If ISO or initial installation must build `core` modules without resolving recipes from `other`, retain `python-build` in `core` and move its four bootstrap prerequisites to `core/python`. This option contains 12 Python modules within the report's scope, not 14. Wheel and Pip remain in `other/python`, subject to checking consumers outside this subgraph.

| Module | A — Reduced core | B — Self-contained core |
|---|---|---|
| python | core | core |
| python-flit-core | other | core |
| python-installer | other | core |
| python-pyproject-hooks | other | core |
| python-packaging | other | core |
| python-build | other | core |
| python-wheel | other | other |
| python-pip | other | other |
| python-setuptools | core | core |
| python-six | core | core |
| python-markupsafe | core | core |
| python-jinja2 | core | core |
| python-pefile | core | core |
| python-pyelftools | core | core |
| **Total core / other** | **7 / 7** | **12 / 2** |

```text
A — Reduced core                B — Self-contained core (Python subgraph)
+----------------------+        +--------------------------------+
| core: 7 modules      |        | core: 12 modules               |
| python + P3          |        | python + bootstrap + P3       |
+----------+-----------+        +--------------------------------+
           |
           | build dependencies           other: wheel, pip
           v
+----------------------+
| other: bootstrap (5) |
| plus wheel, pip      |
+----------------------+
```

In A, `python-build` and the four bootstrap prerequisites in `other` are needed to build the P3 recipes retained in `core`. In B, the analyzed Python chain is closed within `core`; complete ISO independence also depends on modules outside the scope of this report.

### Recommendation and further reduction

I prefer A if ISO testing confirms that resolving recipes from `other` is acceptable. Otherwise, I prefer B over an apparently smaller but unbuildable `core`.

`python-six`, `python-markupsafe`, `python-jinja2`, `python-pefile`, and `python-pyelftools` are not required by the PEP 517 bootstrap itself. I propose retaining them provisionally in `core` until their direct and indirect consumers in the rest of `core`, including optional requirements enabled for the ISO, have been checked. Any of them without consumers required for the base system should move to `other/python`. The same criterion applies to Setuptools if no remaining `core` module needs that backend. If Jinja2 stays in `core`, MarkupSafe must remain available in its dependency closure.

At this stage I do not propose moving these libraries unconditionally based on their general purpose, since the non-Python consumer inventory and ISO manifest have not been reverified for this report.

### Target organization after checking consumers

For a `core` that can independently build Python modules through PEP 517, I propose the following simplification target, distinct from the transitional options A and B:

| Proposed location | Modules |
|---|---|
| `core/python` — PEP 517 bootstrap | `python`, `python-flit-core`, `python-installer`, `python-pyproject-hooks`, `python-packaging`, `python-build` |
| `core/python` — backend, if required by `core` | `python-setuptools` |
| `other/python` — utilities and libraries proposed for relocation | `python-wheel`, `python-pip`, `python-six`, `python-markupsafe`, `python-jinja2`, `python-pefile`, `python-pyelftools` |

The target is 7 modules in `core` and 7 in `other` if Setuptools is required, or 6 and 8 otherwise. Unlike A, this target retains the bootstrap chain in `core`. Any library actually required by a mandatory `core` or ISO consumer must remain in the dependency closure; for example, Jinja2 also requires MarkupSafe. Moving from B toward this target is conditional on a consumer audit and a clean ISO test. This is not a request for immediate relocation.

## 6. Practical validation

- Python 3.14.11 and Bootstrap R1: versions, imports, unique metadata for the seven distributions, and CLI interfaces — PASS.
- Setuptools 84.2.1: installation/import checks and subsequent use as a backend — PASS.
- Six: version, unique metadata, `six.moves.urllib_parse` — PASS.
- MarkupSafe: unique metadata, loaded C extension, HTML escaping and `Markup` — PASS.
- Jinja2: unique metadata, autoescaping, rendering and filters — PASS.
- Pefile: `pefile` and `peutils` imports, version and rejection of an invalid format — PASS.
- Pyelftools: parsing the ELF64 x86-64 Python executable, finding 28 sections and the `.text` section — PASS.

The outcome is **14/14 functionally validated modules within the scope of the checks performed**. The actual `BUILD` inventory passed Bash syntax checking 14/14 and contains no redundant `cd "$SOURCE_DIRECTORY"`. All 13 auxiliary modules use staging before `prepare_install`.

This is not a build result from a fresh Lunar installation or an ISO certification. Nor does it qualify all installed packages: the global Python requirements audit remains open, outside the scope of this report.

## 7. Proposed Moonbase integration

1. Review the 14 recipes and preserve historical `ENTERED` and `REPLACES` fields where applicable; several experimental recipes need these fields restored.
2. Verify the complete build and runtime dependencies of each module, including backend requirements, without assuming that an existing installation proves clean bootstrap correctness.
3. Review consumers in the rest of `core` and the ISO manifest; select A or B and move libraries shown to be unnecessary in `core`.
4. Build from a clean Lunar installation without preinstalled Python dependencies beyond those declared, and test the ISO and initial installation.
5. Only after these checks, officially integrate the recipes and reorganize `core`/`other`. A common Python helper can be proposed separately once the recipes are stable.

The conclusion of this proposal is that Lunar can retain control over the entire Python build and installation process while using modern upstream tools, without using pip as the system package manager. The size of `core` should be determined by the actual dependencies of the base installation, not by the number of Python utilities available.

I would particularly appreciate your feedback on the criteria for separating `core` and `other`, and on the staged PEP 517 build pattern.

## Appendix — Evidence basis

- `LSS-PYTHON-READONLY-20261212-102508.log`: initial installation audit.
- `LSS-PYTHON-BOOTSTRAP-R1.gTmRqB5e.log`: checks of Python and the seven auxiliary bootstrap modules.
- `LSS-PYTHON-P4-INVENTORY-R1-2026-12-12.log`: active recipe inventory, 20,917 bytes, SHA-256 `8476545438e340f0568ff4496529a38231b90207f5786dc621bece26c9c30b0f`.
- P3 functional results and confirmation of manual DEPENDS corrections for Wheel and Pip, communicated on 12 December 2026.

The complete original Moonbase inventory and comparative report R1.1 are not attached here. Figures from that ecosystem-wide audit are not presented as updated results. The historical `core` list is recovered from the technical discussion and must be confirmed against the Moonbase revision used for integration. The report covers only the modules through Pyelftools; it does not authorize changes to Moonbase or the ISO.
