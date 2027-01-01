# Smaller-repo assessment — 2026-12-30

A review of three of the project's smaller repos: current state and a
prioritized list of what each needs next. Nothing here was run on a headset;
items are marked by how far they were verified.

Repos covered:
- `Bubbagum88/Quest1HomeManager`
- `Bubbagum88/half-life-2-stanalone-quest-releases`
- `Bubbagum88/questie-QE-compatatbiltiy`

---

## 1. Quest1HomeManager

**What it is.** A small rooted-Quest-1 app (v0.1, not headset-tested) that lists
installed home environments and applies one by writing the Oculus preference
`environment_selected`, with "use default", "random now" and an auto-rotate
alarm. A **Market** tab searches a bundled `catalog/catalog.json` (~188 direct
homes plus Discord-sheet links) and installs direct APKs as root. CI builds a
signed release APK as an artifact.

**State:** builds in CI; clean, compact code (`MainActivity`, `Homes`,
`Catalog`, `Root`, `RotateReceiver`). No open issues or PRs.

### Problems found

1. **No `main` branch — and it breaks a shipped feature.** The default branch is
   the leftover session branch `claude/project-thread-pw6r4q`; the only other
   branch is `claude/project-thread-ynvw1i` (the two are identical except for how
   the same CI fix landed). But `Catalog.java` hard-codes the "Update list" URL to
   `raw.githubusercontent.com/.../Quest1HomeManager/main/catalog/catalog.json`.
   Because no `main` branch exists, that fetch returns HTTP 404 and the in-app
   **Update list** button always fails. *(Verified by inspection: branch list has
   no `main`; URL is literal in source.)*
2. `AndroidManifest` ships `com.oculus.supportedDevices = quest|quest2` — correct
   for Quest 1 (`quest` = Quest 1 codename). No action; noted so it isn't "fixed"
   by mistake.
3. Auto-rotate uses `AlarmManager.ELAPSED_REALTIME` (non-wakeup). On a headset
   that sleeps, an "every N hours" rotation effectively only fires while awake.
   Design limitation, not a crash.
4. A release signing keystore (`signing/homemanager.jks`) is committed. This is
   the project's deliberate pattern (committed repo keys, same as QE) so `-r`
   reinstall works — flagged only for awareness, not as a defect.

### Quick fix included in this PR
- Guarded the background executor (`MainActivity.bg(...)`): a slow `su` command
  finishing *after* the user backs out of the activity no longer queues work on
  the shut-down executor, which would throw `RejectedExecutionException` on the
  main thread. *(Compile-logic change only; not headset-tested.)*

### Prioritized next steps (for isaac)
1. **Create `main` and make it the default branch**, then delete the two session
   branches. This both fixes the broken "Update list" fetch and the untidy
   default. One-time, isaac's call (repo-admin):
   ```
   # from a clone, with the canonical branch checked out:
   git branch -m claude/project-thread-pw6r4q main
   git push -u origin main
   # GitHub → Settings → Branches → default = main, then delete the session branches
   ```
2. Run the catalog link-checker so entries stop showing `status: "unchecked"`
   (the builder already has the scaffolding; the status pass isn't wired).
3. Headset smoke test of v0.1: apply a home, random, reset, and confirm
   `oculuspreferences --getc environment_selected` round-trips (per project
   rule, isaac runs the device steps).

---

## 2. half-life-2-stanalone-quest-releases

**What it is.** The HL2Quest (Half-Life 2 / Episodes / Portal 1&2) standalone-VR
release + resources repo, with an active **`quest1/`** sub-project: a byte-exact
APK patcher (`quest1_patch_apk.py`) that makes the Quest-3-targeted APK run on
the Quest 1. The quest1 README documents six headset-confirmed fixes (WebView
syntax, OpenXR 1.0, DXVK Vulkan features, DX9 sRGB/DXT caps, VR intent category,
compressed-vertex formats). Portal reaches the main menu and loads Test Chamber
00 at ~15–26 fps; **not yet playable**.

**State:** `quest1/` work is real and well-documented; the patcher verifies every
byte it changes. No open issues/PRs. Last activity 2026-11-19.

### Problems found (release hygiene / metadata drift)

1. **Version metadata is inconsistent.** `VERSION` = `1.01`; the committed APK is
   `HL2VR-Standalone-0.983.apk`; `RELEASE_NOTES_*.md` run up to `1.02`; the
   `quest1/` README patches "1.02". Three different version stories in one repo.
2. **`SHA256SUMS.txt` references a file that isn't in the tree.** It lists
   `hl2quest-vr.apk`, but the committed APK is `HL2VR-Standalone-0.983.apk`, so the
   checksum can't be verified against anything present.
3. **No GitHub Releases.** A "releases" repo ships its 51 MB APK committed in-tree
   instead of as a release asset; the repo is ~460 MB largely from committed game
   textures/fonts under `vr_game_resources/` (e.g. a 67 MB `player.vtf`, Source
   `.vtf`/`.ttf`, menu logos, Meta controller art). Per the project's standing
   rule ("keep creative ASSETS out of public repos"), this is worth a deliberate
   decision — though much of it is inherited from the upstream HL2Quest mod.

### Prioritized next steps (for isaac)
1. **Reconcile version metadata**: pick the canonical version, make `VERSION`,
   the committed/attached APK name, and `SHA256SUMS.txt` agree, and regenerate the
   checksum against the actual asset. (Not done here — the canonical version is
   isaac's call, not something to guess.)
2. Decide whether large binaries (APK + Source assets) belong in-tree or as
   GitHub release assets / out of the public repo, against the assets rule.
3. Continue `quest1/` toward playable Portal: the README's open list (crouch
   shatters Chell's model — "bad bone weights"; missing `v_hands.vtf`; DXVK
   geometry-shader layered copies; launching from the in-app Play button;
   performance). All need the headset.

---

## 3. questie-QE-compatatbiltiy

**What it is.** A cross-platform (.NET + Qt/QML) desktop multitool for Quest
headsets: detects the connected headset (adb or fastboot), shows model / firmware
/ lock state, downloads & flashes firmware from the community archive, reboots,
wipes/clears cache, and skips FirstTimeNux. Bundles adb/fastboot for Windows and
Linux and packs into a single self-extracting executable. Named a "fork to start
work connecting to QE … and PC↔Quest management."

**State:** the most feature-complete of the three; detection logic handles Quest
1–4/Pro/emulator and both adb & fastboot lock-state paths (the recent
"unlocked-before-locked" ordering fix is in). No open issues.

### Problems found

1. **Open PR #2 ("Add a mods page — Vector, QuestEnhancer, Betta") has sat since
   2026-12-14**, mergeable, +570 lines. It wires one-tap install/remove of
   community mods (Vector via Magisk, QE/Betta via `adb install`), sha256-checked.
   It's the main pending item — needs isaac's review + a real-headset pass (the PR
   body lists exactly what wasn't tested: the first-`su` Magisk prompt, Vector's
   asset-name match, Windows `adb install` output).
2. The "connecting to QE" goal in the description/name is not yet realized beyond
   PR #2's installer — there's no live QE integration (reading/writing QE's config
   or talking to its CLI).

### Prioritized next steps (for isaac)
1. **Review & merge (or iterate on) PR #2**, then headset-verify its three
   open checks.
2. Decide the real "QE compatibility" scope: just an installer (PR #2), or
   actual config/CLI interop with QuestEnhancer. The planned `qe` CLI
   (see project memory) would be the natural bridge.
3. Minor: the committed adb binaries lack the execute bit on Linux dev builds
   (the launcher fixes it for releases) — fine as-is, noted.

---

## Cross-repo themes

- **Leftover session branches as defaults.** Quest1HomeManager's default is a
  `claude/project-thread-*` branch; questie also still has one such branch
  alongside `main`. Standardizing on `main` avoids surprises (and, in Q1HM's
  case, fixes a live bug).
- **Metadata/asset hygiene in the releases repo** is the highest-value cleanup
  once versions are reconciled.
- **One stale PR (questie #2)** is the single biggest unblock — it's done work
  waiting on a headset pass + merge.
