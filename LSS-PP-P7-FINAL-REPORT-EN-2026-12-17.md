# Lunar Linux — Build resource management

**Final contribution report · 17 December 2026**  
Linux Engineering Team (LET) · LSS / PP-P7

## 1. Objective and scope

The aim is to reduce uncontrolled use of caches under HOME and reuse dependencies across builds through native toolchain mechanisms. The changes are limited to a small set of BUILD recipes in Moonbase Other, without restructuring Moonbase, modifying Core or introducing a new cache manager in Lunar.

The five recipes described below are present in the Other archive supplied on 17 December 2026. Commits have been confirmed by the contributor; remote publication and general maintainer acceptance have not been independently verified here. We do not propose applying these solutions automatically to other modules.

## 2. Nim: local bootstrap cache

**Module:** `compilers/nim`, 2.4.4.

**Problem.** The compiler bootstrap already used an explicit local cache, but Nifler, Nifmake and the NimRTL library used `/root/.cache/nim` by default. Temporary build products were therefore created outside the build tree.

**Solution.** Add a single instruction at the beginning of BUILD:

```diff
+export XDG_CACHE_HOME="$PWD/.lss-cache" &&
+
 export PATH=$SOURCE_DIRECTORY/bin:$PATH &&
```

No upstream bootstrap scripts or explicit `nimcache/r_linux_amd64` settings are changed.

**Validation.** The Lunar rebuild confirmed all three local destinations, `.lss-cache/nim/{nifler_r,nifmake_r,nimrtl_r}`, and bootstrap convergence (`executables are equal: SUCCESS!`). The manifests of the two monitored caches (`/root/.cache/nim`, `/root/.nimble`), containing 14,080 entries before and after the build, remained identical. The installation inventory and recipe were unchanged. Nim 2.4.4, Nimble 0.28.1 and the existing NIMC 0.2.4 executable were checked under UID 1000; final product checksum checks passed.

**Benefit and limitation.** One additional functional line localizes the observed temporary products. A permanent Nimble cache is not required. Bootstrap can still use the network and ccache. Evidence consists of before/after snapshots and recovered compile records, not continuous monitoring; the original complete runner log was unavailable during recovery.

## 3. Go: separate, reusable caches

**Modules:** `filemanagers/lf` r42 and `devel/shfmt` 3.14.1.

**Problem.** Default Go caches can be tied to the build user's HOME. Commands such as `go clean -modcache`, present in existing recipes, delete the entire selected module cache, including reusable dependencies. Downloading and compiling are not always explicitly separated.

**Solution.** Use existing Go mechanisms with persistent module and build caches and a local GOPATH. Common excerpt from the qualified BUILD recipes:

```bash
export GOENV=off GOWORK=off GOTOOLCHAIN=local &&

export GOMODCACHE=/var/cache/lunar-build/go/modules &&
export GOCACHE=/var/cache/lunar-build/go/build &&
export GOPATH="$PWD/.lss-go" &&
export GOBIN="$GOPATH/bin" &&

export GOPROXY=https://proxy.golang.org GONOPROXY=none &&
export GOSUMDB=sum.golang.org GONOSUMDB=none &&
```

The recipes create directories with `umask 077` in a subshell, download dependencies using `go mod download`, then run `GOPROXY=off go mod verify`. `lf` uses `go mod vendor` and `./gen/build.sh -mod=vendor` with `GOPROXY=off`; `shfmt` builds from `cmd/shfmt` with `GOPROXY=off` and `-mod=readonly`. Both check that `go.mod` and `go.sum` remain unchanged. Installation remains under Lunar's control through `prepare_install`.

**Validation.** On Lunar 66 with Go 1.27.5, both modules were rebuilt and installed: `lf` in 15.000 s and `shfmt` in 9.590 s with a warm cache. All 21 ZIP archives in the module cache had an identical SHA-256 manifest before and after. Installation inventories, binary archive integrity, permissions and unprivileged checks passed. An earlier experiment also verified removal and restoration of `lf` from its Lunar binary archive without changing the ZIP manifest.

**Benefit and limitation.** Dependencies can be reused across builds and are separate from Lunar binary packages. Timings are observations, not comparative benchmarks. `GOPROXY=off` is not OS-level network isolation, and `go mod download` can access the network. The pilot's explicit proxy/checksum policy is intended for public modules, not every Go configuration. `shfmt --version` reports `(devel)` in this build; the functional test passed.

## 4. Cargo: persistent cache, build after fetch

**Module:** `bluetooth/bluetui`, 0.7.1.

**Problem.** Cargo dependencies are reusable, unlike local products in `target/`. A workflow without explicit separation can use HOME for caching and download dependencies during compilation.

**Solution.** Build-phase excerpt from the current BUILD recipe:

```bash
export CARGO_HOME=/var/cache/lunar-build/cargo &&
export CARGO_TARGET_DIR="$PWD/target" &&

(umask 077 && mkdir -p "$CARGO_HOME") &&

cargo fetch --locked &&
cargo build --release --locked --offline &&
```

The executable is then checked and installation proceeds through `prepare_install`. `Cargo.lock` is respected; no new dependency resolver is introduced.

**Validation.** The private pilot preserved 492 `.crate` archives, added 181 with checksums verified against the lockfile and completed the offline Cargo build in 5m45.554s. The manifest of all 673 archives remained identical between fetch and build. The executable passed `--version` and `--help` checks under UID 1000.

**Benefit and limitation.** Dependencies can be reused without keeping `target/` products in a shared global cache. `--offline` controls Cargo, not every possible build process. The pilot did not install Bluetui through Lunar or exercise Bluetooth; qualification covers BUILD and CLI checks, not full runtime operation.

## 5. Targeted correction: duf

**Module:** `utils/duf`, 0.9.1.

**Problem and solution.** The executable output variable did not match the module variable used during installation:

```diff
-    -o "$NODULE" . &&
+    -o "$MODULE" . &&
```

**Validation.** The contributor rebuilt the module and confirmed the effective BUILD, version 0.9.1 and execution under UID 1000. `duf /` displayed ext4 filesystem usage information.

**Limitation.** This correction is independent of caching. `go clean -modcache` remains in the duf BUILD; its isolated removal is not proposed without an explicit cache policy for that module.

## 6. Integration recommendations and limits

- Keep these examples limited in scope and evaluate additional modules individually only when a concrete problem is demonstrated.
- Persistent build caches remain separate from `/var/cache/lunar` and package inventories; access is private in the tested configuration. `umask 077` is limited to cache creation, while Lunar build/install uses `umask 022`. Ownership and permissions of pre-existing caches must be checked separately.
- No automatic cache deletion or new global cache administration policy is proposed. Cache size, concurrent builds and retention are separate topics if they become necessary.
- No general migration of Python modules is proposed. Python experiments retained in zlocal are outside the community contribution portfolio.

**Conclusion:** four modules demonstrate native cache management mechanisms for Nim, Go and Cargo; a fifth fixes a specific recipe error. No new Lunar Script System functions are needed for these solutions.

## Technical references for verification

`other.tar.gz` archive (17 December 2026), SHA-256 `2dc500a1999058b6ed0157aa5b890576c3b336a4f61993545698ca9cdc50b60b`.

| BUILD in Other | SHA-256 |
|---|---|
| compilers/nim | `2f713bba0b992c10a166401e32b82bc34630962643c7e3b53bf4743475ff9a57` |
| filemanagers/lf | `c188d1dff02a7968ee41270a943edcb5c96e8c5618e764d07e1290c77e7927b5` |
| devel/shfmt | `3ed84c65f008b9893c018be0c4d266919b99e7e1428d8c27cf39413a2c75f871` |
| bluetooth/bluetui | `178389f9f94d1c2b91e5834c26d247dc3c96cab8bbbfb9c5c51fd0e076f330ff` |
| utils/duf | `cd61d6cffeb7922b5e54c61e2e55e2450df18f1f3ad18a9ca4b2d681c14ee060` |

Evidence retained separately: `LSS-PP-P6.2.2-NIM-BOOTSTRAP-EVIDENCE-R1.log`, `LSS-PP-P4.3-GO-CONSOLIDATION-R1.log`, `LSS-BI-P10-GO-REMOVAL-RESURRECTION-R1.log`, `LSS-PP-P4.4.1-BLUETUI-CARGO-PILOT-R1(2).log`, `LSS-PP-P4.4.2-BLUETUI-BUILD-PERSISTENCE-R1-FIX1.log` and the duf terminal output provided by the contributor on 17 December 2026. The principal logs report zero TEST_EXIT and TEE_EXIT. No full upstream qualification or remote commit verification is claimed.
