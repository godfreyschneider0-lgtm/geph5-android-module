# Maintenance guide — the patch series and upstream syncs

This is the operational manual for `patches/` and `apply-patches.sh`: how to keep
the series healthy day to day, and exactly what to do when a new geph5 release
lands upstream. Design rationale (why a patch series instead of a merge) lives in
[`patches/README.md`](patches/README.md); user-facing module docs live in the
[top-level README](README.md).

Everything here is mechanical on purpose. If a step ever requires hand-editing a
patch hunk, that step is wrong — re-derive instead (§6).

## 1. The model in one screen

```
                    this repo (ours)                     geph-official/geph5
 ┌────────────────────────────────────────────┐    ┌──────────────────────────┐
 │ android/         module scripts, templates │    │ pristine history         │
 │ patches/       9 patches+BASE+APP_VERSION  │    │ (never edited by us)     │
 │ apply-patches.sh applies series ───────────┼───▶│ upstream/ pristine clone │
 │ patches/regenerate.sh  re-exports series   │    │ pinned at patches/BASE   │
 └────────────────────────────────────────────┘    └──────────────────────────┘
```

| Thing | Owner | Notes |
|---|---|---|
| `android/**`, `patches/**`, `apply-patches.sh`, READMEs | ours outright | never patched onto anything |
| `binaries/geph5-app/{Cargo.toml,src/{cli,client,platform,supervisor,manager}.rs}`, `libraries/geph5-misc-rpc/{Cargo.toml,src/manager_control.rs}` | upstream's files, **patched** | the nine files the series touches |
| `upstream/` | upstream, pristine | build input; stays at the commit named by `patches/BASE` |

Two trees matter and they are not the same thing:

- **`upstream/` (a plain, gitignored clone)** — pristine upstream at the pinned
  commit;
  `apply-patches.sh` writes our delta into its *working tree* to produce a
  buildable tree. It is scratch: reset it any time (§4).
- **The fork history of this repo** — the permanent record of "upstream + our
  delta". `patches/regenerate.sh` *exports* the series from it. This is the
  source of truth for patch content; see §3 before your first sync.

**Deliberate deletions from the fork tree.** Upstream's own CI is not ours:
`.github/workflows/build_and_upload.yml` builds the musl client/bridge/exit/
broker and `rclone`s them into upstream's Cloudflare R2 bucket, and
`.github/workflows/main.yml` posts issue events to a Telegram chat. Both were
inherited with the full-tree layout, are keyed to a `master` branch and to
upstream's secrets, and have been deleted on purpose. If a sync ever reports a
modify/delete conflict on either path, keep the deletion. The only workflow
here is `upstream-sync.yml`.

## 2. Anatomy of the series

Six patches carry the original Android support; three more (0007-0009)
carry the dual-install feature (an unprivileged Termux service alongside
the root module). One upstream file each, applied in filename order —
sorted least-fragile first, so a reject on the big `platform.rs` patch never
costs you the one-line `Cargo.toml` cfg:

| # | Patch | What it does | Fragility |
|---|---|---|---|
| 1 | `geph5-app-cargo-libc-android` | libc target cfg gains `android` | negligible |
| 2 | `manager-control-android-sock` | dual-mode socket resolution via `android_state_dir()` (euid/HOME/`GEPH5_STATE_DIR`) | low |
| 3 | `cli-register-subcommand` | `register` enum variant | low |
| 4 | `client-register-command` | `register` implementation (PoW signup) | low |
| 5 | `vpn-android-cfg` | cfg widening so android reuses the linux backend | medium |
| 6 | `platform-android` | real Android behaviour: state paths, no service user, unprivileged manager allowed, HOME-less KDE skip | **high** — 1946-line file, upstream touches it monthly |
| 7 | `misc-rpc-cargo-libc-android` | android libc dep for the euid probe | negligible |
| 8 | `supervisor-pac-port` | `PAC_ADDR` const → `pac_addr()` with `GEPH5_PAC_PORT` override | low |
| 9 | `manager-pac-caller` | one-line follower of 8 in `manager.rs` | negligible |

Each `patches/NNNN-*.patch` file is two concatenated parts:

1. **Header** (everything above the `---` line) — human-written prose: what the
   change does, how fragile, what it deliberately leaves unfixed. Masters live
   in `patches/headers/*.header`; `regenerate.sh` copies them verbatim and never
   overwrites them.
2. **Diff** (everything below `---`) — machine-derived `git diff` output for
   exactly one file. Never edit this by hand; it is regenerated (§6).

`patches/BASE` holds the upstream commit the series is written against;
`patches/APP_VERSION` holds the app release that commit corresponds to.

Invariants — breaking these is how the model rots:

- `git apply` only, never GNU `patch -p1`. GNU patch applies with *fuzz*,
  silently accepting drifted context and leaving a tree that compiles while
  gating on the wrong platform. `git apply` lands exactly or fails loudly.
- One file per patch; numbering = application order = fragility rank.
- Patch hunks are derived output, not source. Change content via §6, never via
  the `.patch` file.
- The crate only compiles with **all nine** applied — `client.rs` calls into
  `platform.rs`. A half-applied series is worse than none: it builds and then
  misbehaves at runtime.

## 3. Where patch content comes from — read before your first sync

`patches/regenerate.sh <base>` produces each patch as:

```bash
git diff <base>..HEAD -- <that patch's file>
```

run **in this repo**, against the commit currently checked out. Consequences:

1. **HEAD must be a full-tree commit** whose tree is "the new base plus our
   delta" — call it the *fork tip*. That is `main`.
2. **Never bump BASE and regenerate before absorbing the new base into the fork
   tip.** If HEAD still carries the old base, `git diff <new-base>..HEAD`
   includes *reversals of upstream's changes* — verified: regenerating against
   `55dcced` with a pre-merge tip produces patches that downgrade
   `geph5-broker-protocol` 0.4.3 → 0.4.0 and friends. The series would apply,
   build, and silently revert upstream's release.
3. **A tree-less HEAD breaks regeneration.** `git diff <base>..HEAD -- <path>`
   degenerates to whole-file deletions and `regenerate.sh` exports garbage.

**Chosen layout (2026-10-06): the full-tree tip — `main` *is* the fork tip.**
The repo deliberately carries the whole geph5 workspace at its root: the
other 224 files are never compiled, but they make the tree readable
("what does upstream actually look like?") and they are what
`regenerate.sh` diffs against. `upstream/` is **not** a submodule — it is a
plain, gitignored pristine clone used as the build input, pinned by
convention to `patches/BASE` (the build scripts bootstrap it automatically on
first use and apply the series to it). The rejected alternative — a
submodule-only tip plus a `fork` branch carrying the tree — is documented
here so nobody re-proposes it casually: it mechanically pins the upstream
checkout, but costs a two-branch publish ritual for every series change.

`git status` must be clean before §5 step 3.

## 4. Day-to-day cheat sheet

```bash
./apply-patches.sh --check upstream/      # does the series still apply cleanly?
./apply-patches.sh upstream/              # apply (idempotent; re-run after failures)

git -C upstream status -s                 # afterwards: exactly the 9 files, modified

cd upstream && cargo check -p geph5-app -p geph5-client \
    --target aarch64-linux-android        # quick compile gate (needs NDK linker setup)

./android/build-module.sh [--arch arm64]  # full build; applies the series itself
                                         # and refuses to build an unpatched tree

git -C upstream reset --hard HEAD         # reset the build tree back to pristine
git -C upstream clean -fd                 # drop untracked; ignored dirs (target/) survive
```

Idempotency works by reverse-checking: a patch where
`git apply --check --reverse` succeeds is reported `skip … (already applied)`,
so re-running after a mid-series failure resumes instead of duplicating.

Module versioning is derived, not typed: `VERSION` comes from
`upstream/Cargo.toml`'s workspace version and `VERSIONCODE` from
`git -C upstream rev-list --count HEAD` — both follow the upstream/ checkout,
so a synced release needs no manual version edits. The one record a sync must
update by hand is the app-tag mapping: the version ledger at the end of §5.

## 5. Syncing a new upstream release

### Step 0 — resolve the release to a base commit

**Policy — track released app builds; since 5.9.3 that means geph5 `master`.**
Until 5.9.1 the base was the geph5 commit pinned by the newest `gephgui-pkg`
tag. That mechanism is dead: upstream stopped pushing tags (public tag list
still ends at `v5.9.1`, 2026-09-27) and now cuts releases on its own build
machines and uploads them to `dl.geph.io` (`build-common.bash` in
`gephgui-pkg` describes exactly that local-build flow). The 5.9.3 APK went up
2026-11-23 while `gephgui-pkg`/`geph-android` on GitHub still pin geph5
`1f65e9e` (0.4.2).

The release signal is therefore the published metadata:

```bash
curl -fsSL https://dl.geph.io/geph-releases/metadata.yaml
# android-stable:
#   version: 5.9.3
#   sha256: ef5741fb…
```

and the base is **geph5 `master` HEAD at release time**, because that is what
the released binaries are built from. Verify that claim with a fingerprint
instead of trusting this paragraph — the shipped binary's tracing paths are
compiled-in source line numbers:

```bash
curl -fsSLO https://dl.geph.io/geph-releases/android-stable/5.9.3/geph-android.apk
unzip -o -q geph-android.apk lib/arm64-v8a/libgeph.so -d /tmp/apk
strings -a /tmp/apk/lib/arm64-v8a/libgeph.so \
  | grep -oE 'binaries/geph5-client/src/[a-z_/]+\.rs:[0-9]+' | sort -u

# then check one of those (file, line) pairs against master HEAD:
git -C upstream show cf2d90f:binaries/geph5-client/src/early_death.rs | sed -n '23p'
```

On 2026-11-23 that printed `binaries/geph5-client/src/early_death.rs:23`, and
`early_death.rs` does not exist at all in 0.4.2 — so 5.9.3 ships 0.5.5-era
master code, not the 0.4.2 the public submodule pins claim.

Consequences for this repo:

- `patches/APP_VERSION` records which app release the series was synced to
  (the workflow's short-circuit key); `patches/BASE` stays the commit.
- `android/build-module.sh` still names the zip after the *crate* version, so
  a 5.9.3 sync produces `v0.5.5` artifacts, not `v5.9.3` — expected.
- If a specific fix needs a non-HEAD commit, say so in the ledger below.

A Geph *app* version is not a geph5 *crate* version, and app tags skip numbers
(`v5.9.0` does not exist). To read the crate version of a resolved base:

```bash
git -C upstream show <sha>:Cargo.toml | sed -n 's/^version = "\(.*\)"/\1/p' | head -1
```

### Step 1 — fetch, and point the build tree at the new base

```bash
git fetch official                  # main repo: brings new upstream commits in
                                    # for the fork merge in step 3
git -C upstream fetch origin
git -C upstream checkout <new-base>
```

### Step 2 — triage

```bash
./apply-patches.sh --check upstream/
```

- `6/6 ok` → fast path; the merge in step 3 will almost certainly be
  conflict-free (the two checks agree: series clean against `55dcced` ⟺
  `git merge-tree` clean for the same pair).
- any `REJECT` → conflict path; the merge in step 3 will conflict in exactly
  those files.

Either way you still perform step 3 — see the §3 rule.

### Step 3 — absorb the base into the fork tip (mandatory, both paths)

On the fork tip (`main` today, or the `fork` branch under Option A), with a
clean `git status`:

```bash
git switch main                      # or: git switch fork
git merge <new-base>
```

- **Fast path:** the merge lands by itself. Commit it.
- **Conflict path:** resolve each conflict by keeping *our cfg arms merged with
  their refactor* — e.g. upstream's new `any(target_os = "linux", …)` must gain
  `target_os = "android"`, not pick a side. Then:

  ```bash
  cd upstream && cargo check -p geph5-app -p geph5-client \
      --target aarch64-linux-android   # the resolved tree must compile
  ```

  Commit the merge. This commit is the new fork tip — the permanent record of
  "new base + our delta".

Do not skip this because the build already works from `upstream/`. The fork tip
is what the series is exported from; letting it drift one release means the
next `regenerate.sh` silently exports reversals (§3, consequence 2).

### Step 4 — re-export the series

```bash
./patches/regenerate.sh <new-base>
git diff -- patches/
```

- Fast path: nine lines of `unchanged`, only `patches/BASE` (and
  `patches/APP_VERSION`) move. Review, done.
- Conflict path: the patches whose files drifted get new hunks; headers are
  preserved verbatim. Read the diff — it is the reviewable form of the merge
  you just did.

### Step 5 — build and verify

```bash
./android/build-module.sh             # VERSION/VERSIONCODE follow the checkout
nix build .#geph5                     # Linux side of the same series
```

The Nix build re-applies the whole series with `git apply` in a clean sandbox,
so it doubles as an independent check that the regenerated patches still land
exactly; it also diffs the tree's `Cargo.lock` against the one the vendor
directory was built from, so a fork lock that does not match the patched
`Cargo.toml`s fails loudly (the derivation seeds the tree with the repo's lock
in `prePatch` — see `nix/package.nix`). After a BASE
bump the first run fails on the source hash — paste the `got: sha256-…` into
`upstreamHash` in `flake.nix` (see `nix/README.md#updating`) and rebuild.

The Android half needs an NDK plus `perl` and `make`: since 0.5.x the tree
vendors openssl, and its `Configure`/`make` runs at build time. NDK r23+
ships no per-triple binutils wrappers, so `android/build-module.sh` creates
`aarch64-linux-android-ranlib`-style symlinks to the `llvm-*` tools under
`upstream/target/ndk-shims/` and prepends them to PATH — see
[README.md](README.md#build-requirements-geph5-05x).

Optionally prove the series faithful (§7) before shipping. Artifacts land in
`android/dist/geph5-ksu-<version>-{arm64,x64}.zip`.

### Step 6 — record the sync

Module artifacts need nothing here: `module.prop` and the zip names derive
from the upstream/ checkout automatically (§4). Two human records do:

1. Append a row to the version ledger below.
2. Refresh the current-pin sentences in `README.md` ("Which version is
   this?") and `patches/README.md` ("Version pinning") to the new
   app release / sha / crate version.

The mechanical part of the row:

```bash
base=$(cat patches/BASE)
ver=$(git -C upstream show "$base":Cargo.toml \
        | sed -n 's/^version = "\(.*\)"/\1/p' | head -n1)
echo "base=$base crate=$ver"    # add the app tag from Step 0 by hand
```

### Version ledger

Every completed sync appends one row. Newest last. If a base was ever taken
from something other than a released app build, say so and why in a note.

| Date | App release | Base (`patches/BASE`) | Crate version | Module zip |
|---|---|---|---|---|
| 2026-10-06 | 5.9.1 (`gephgui-pkg` tag `v5.9.1`) | `1f65e9e` | 0.4.2 | `geph5-ksu-v0.4.2` |
| 2026-11-23 | 5.9.3 (`dl.geph.io` `android-stable`, no public tag) | `cf2d90f` | 0.5.5 | `geph5-ksu-v0.5.5` |
| 2026-12-13 | 5.9.4 (`dl.geph.io` `android-stable`, no public tag) | `f925cab` | 0.5.7 | `geph5-ksu-v0.5.7` |

**Note on 5.9.3** — the base came from geph5 `master` HEAD, not from a tag,
because upstream stopped pushing tags after `v5.9.1` (fingerprint check in §5
step 0). The merge conflicted only in `libraries/geph5-misc-rpc/Cargo.toml`
(dependency version bumps); `patches/0001` and `patches/0007` needed nothing
but fresh index/context lines. The workspace moved to `edition = "2024"` and
SQLx 0.9 in this jump — that is the biggest upstream change the series has
absorbed so far.

**Note on 5.9.4** — first sync where CI triage caught real drift instead of
context noise (`upstream-sync` run 49010527928, issue #4): `patches/0005` and
`patches/0007` rejected against `f925cab`. Upstream's `abc647b`/`bf9e16a`
("Simplify geph5-app Windows and macOS VPN backends", multi-session engine)
lifted every per-platform `cfg` block out of `vpn.rs` into a uniform backend
interface (`setup`/`reconcile`/`packet_mode`/`bind_indices`/`phys_dns`/
`wait_network_change`, all taking `allow_lan` and `service_user`). Android
still resolves to the `linux` backend, so patch 0005 shrank from twelve cfg
attributes to the three selection points at the top of the file, and `vpn.rs`
no longer needs touching when the backends change again. `patches/0007`
conflicted only on context (broker-protocol 0.5.7, sillad-meeklike 0.2.4,
new scopeguard in `geph5-misc-rpc`). The merged `Cargo.lock` needed one
`cargo update -w` line (`libc` for the android `geph5-misc-rpc` target table)
on top of upstream's lock. The known "requires a service user" limit for
full-tunnel mode is unchanged.

## 6. Changing the series itself

All changes funnel through the same loop: **change the content in the fork-tip
tree, commit, regenerate.** The `.patch` files are output, never input.

- **Change a patch's behaviour** — edit the file in the fork-tip checkout
  (working tree has the full tree), compile-check, commit, then
  `./patches/regenerate.sh` (no argument = current BASE). Review
  `git diff -- patches/`.

- **Add a new upstream file to the series** — three pieces, all required:
  1. write the prose header `patches/headers/<stem>.header` (Subject line +
     body, mirroring the existing six);
  2. register the file in the `TARGETS` map inside `patches/regenerate.sh` —
     a patch whose file is not in `TARGETS` will never materialize;
  3. make the change in the fork-tip tree, commit, `./patches/regenerate.sh`.
  Choose the `00NN-` number to match the new patch's fragility rank, since
  numbering is application order. Renumbering the later patches (renames +
  headers together, `Subject: [PATCH n/N]` lines included) is the pure form;
  appending after the current last patch is acceptable when the renumber
  churn isn't worth it — patches apply per-file and independently, so order
  affects review ergonomics, not outcomes. That is how 0007-0009 were added.

- **Edit prose only** — edit `patches/headers/<stem>.header`, then re-run
  `./patches/regenerate.sh` to propagate it into the `.patch` file.

- **Remove a patch** — revert its change in the fork-tip tree, commit, delete
  the `.patch`, its header, and its `TARGETS` entry, then regenerate and
  confirm the other five report `unchanged`.

## 7. Proving the series is faithful

The strong check: the pinned tree plus the series must equal the built tree
byte for byte, `Cargo.lock` included. Identical sources and lock mean an
identical build, so equality here substitutes for a re-build.

```bash
git -C upstream reset --hard HEAD && git -C upstream clean -fd   # pristine
./apply-patches.sh upstream/                                     # series applied

git -C upstream worktree add --detach /tmp/verify "$(cat patches/BASE)"
./apply-patches.sh /tmp/verify
diff -rq --exclude=.git --exclude=target upstream/ /tmp/verify \
  && echo "series is faithful"                                    # expect: no output
git -C upstream worktree remove --force /tmp/verify
```

`--exclude=target` keeps build output out of the comparison; everything else —
including `upstream/Cargo.lock` — must match exactly.

## 8. Troubleshooting

| Symptom | Meaning | Fix |
|---|---|---|
| `REJECT <patch>` during `--check` or apply | upstream context drifted under that hunk | do not hand-edit the patch; run the §5 sync (step 3 conflict path) |
| `CONFLICT <patch>` in `--3way` | drifted context that git can phrase as a merge | resolve the marked files in `upstream/`, `git -C upstream add` them, re-run — already-applied patches are skipped |
| `error: <file>: does not match index` from `--3way` | misleading classic: the target tree has unstaged drift; 3way rebuilds "ours" from the index | `git -C upstream add` or reset the drift first |
| `--check` passed but `--3way` conflicts | `--check --3way` never predicts conflicts — it only asks "could I reconstruct enough to try" | trust the real apply, not the dry-run |
| tree was patched with `patch -p1` at some point | fuzz may have landed hunks in the wrong place while still compiling | `git -C upstream reset --hard HEAD`, redo with `git apply` |
| series reports 6/6 but runtime gates on the wrong platform | a fuzzed or half-applied series (e.g. `platform.rs` missing) compiles and misbehaves | reset `upstream/`, re-apply, verify §7 |
| `regenerate.sh` output looks like whole-file deletions | it ran with a tree-less HEAD (§3 consequence 3) | re-run with the fork tip checked out |
| `regenerate.sh` wants to downgrade dependencies | BASE was bumped without absorbing the base into the fork tip (§3 consequence 2) | do §5 step 3 first, then regenerate |
| upstream renamed/moved a patched file | the `TARGETS` map and headers reference dead paths | update `TARGETS` + headers, fix the fork tree, regenerate |
| patch 6 (`platform.rs`) rejects after a big upstream refactor | expected; that file is the designated fragile point | prefer re-derivation over hand-merging: resolve once in the fork merge, export via `regenerate.sh` |
| `aarch64-linux-android-ranlib: not found` during the Android build | vendored openssl derives `RANLIB` from the target prefix; NDK r23+ has no such wrapper | `build-module.sh` already shims it into `upstream/target/ndk-shims/`; if you build by hand, add those symlinks or set `RANLIB_<target>` |
| merge conflicts in `libraries/geph5-misc-rpc/Cargo.toml` only | upstream bumped `geph5-broker-protocol` / `sillad-meeklike` under our android `libc` table | keep their versions, keep our `[target.'cfg(target_os = "android")']` block |
| modify/delete conflict on `build_and_upload.yml` / `main.yml` | they are upstream's CI and are deleted here on purpose (§1) | keep the deletion |

## 9. Companion documents

| Document | Role |
|---|---|
| [`README.md`](README.md) | user-facing: install, usage, limitations |
| [`patches/README.md`](patches/README.md) | design rationale, patch-by-patch fragility notes, trap war stories |
| [`android/ksu/README.md`](android/ksu/README.md) | on-device module operation (`gephctl`, `service.sh`) |
| [`android/termux/README.md`](android/termux/README.md) | the unprivileged Termux install (deb, `gephsvc`, runit supervision) |
| this file | operations: keeping the series correct and syncing upstream |
