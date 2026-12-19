# 🎫 [BL-NR-021] Fix 1.20.1 / 1.21.1 Startup Crash: Tighten `dasik-library` Dependency Floor & Ship `ModVersionGuard`-Free Builds (GitHub Issue #2)

- **Ticket ID**: `[BL-NR-021]`
- **Category**: `[BUGFIX]`
- **Priority**: `[CRITICAL]`
- **Status**: `✅ RESOLVED`
- **Target Component(s)**: `Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/src/main/resources/fabric.mod.json`, `Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/gradle.properties`, `Natural Reproduction v1.21.1/Natural Reproduction 1.21.1/src/main/resources/fabric.mod.json`, `Natural Reproduction v1.21.1/Natural Reproduction 1.21.1/gradle.properties`
- **Target Anchors**: `1.20.1`, `1.21.1` *(verify `1.21.11` unaffected — confirmed uses vanilla `GameRuleCategory` `class_5198`)*
- **Date Added**: `2026-12-19`
- **Repository**: [Rifaditya/DG-natural-reproduction](https://github.com/Rifaditya/DG-natural-reproduction)
- **GitHub Issue**: [Issue #2 — crash on startup](https://github.com/Rifaditya/DG-natural-reproduction/issues/2)
- **Reported By**: `@fluo4473` (GitHub Issue #2, `2026-11-05`)
- **Changelog Credit**: **Mandatory** in `CHANGELOG.md` and `Doc/Develop/Changelogs/History.md` (`@fluo4473`, GitHub Issue #2)
- **Related Tickets**: [`BL-DASIK-025`](file:///e:/Minecraft%20Project/MC-DasikLibrary/tickets/BL-DASIK-025.md), [`BL-DASIK-030`](file:///e:/Minecraft%20Project/MC-DasikLibrary/tickets/BL-DASIK-030.md)

---

### 🎯 1. Goal & Definition of Done (4-Pillar Architecture)
1. **North Star Objective**: Prevent MC `1.20.1` and `1.21.1` Fabric players from crashing on startup when pairing `Natural Reproduction` with ABI-broken `dasik-library` releases (`1.4.1`/`1.4.2`/`1.4.4+1.20.1` and `1.4.1`/`1.4.2+1.21.1`), align `gradle.properties` to the fixed `1.5.0` bridge line, and document that the legacy `ModVersionGuard` crash is already purged in `1.4.44–1.4.48+1.20.1` (still pending public release queue drain).
2. **System Behavior (Before vs. After)**:
   - *Before*:
     - Public builds `1.4.34+1.20.1` and `1.4.37+1.20.1` crash on startup with `ModVersionGuard.checkClass` looking up Mojang-mapped `net.minecraft.world.entity.animal.Animal` on Intermediary `1.20.1` (`class_1429`) when paired with `dasik-library 1.3.0`/`1.4.0+1.20.1`.
     - Even the newest local build `1.4.48+1.20.1` (and `1.4.48+1.21.1`) declares `"dasik-library": ">=1.1.0+1.20.1"` / `">=1.1.0+1.21.1"` in `fabric.mod.json` and compiles against `dasik_library_version=1.4.0+1.20.1` / `1.4.0+1.21.1`. That allows Fabric Loader to select `dasik-library 1.4.1` or `1.4.2` (crashing with `NoSuchMethodError` on `DynamicGameRuleManager.registerCategory`) or `1.4.4+1.20.1` (crashing with `ClassFormatError` duplicate method!).
   - *After*:
     - `Natural Reproduction` `1.20.1` requires `"dasik-library": ">=1.4.5+1.20.1"` (recommended `">=1.5.0+1.20.1"` if matching current studio baseline; check API needs first) and `1.21.1` requires `"dasik-library": ">=1.4.3+1.21.1"` (recommended `">=1.4.5+1.21.1"` / `">=1.5.0+1.21.1"`), so Fabric Loader cleanly refuses incompatible `1.4.1`/`1.4.2`/`1.4.4` JARs at dependency resolution time with a clear message instead of a fatal `NoSuchMethodError` or `ClassFormatError`.
     - Builds containing both the `ModVersionGuard` purge (`>=1.4.44+1.20.1`) and the tightened dependency floor are prioritized for public release on Modrinth/CurseForge.
3. **🚫 Anti-Goals (3+ Strict Boundaries / Do Not Touch)**:
   - ❌ **Do NOT edit the stale root source tree** at `Natural Reproduction/src/main/java/...` (`1.4.49+26.3` leftover copy). Edit only the versioned anchor folders (`Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/` and `Natural Reproduction v1.21.1/Natural Reproduction 1.21.1/`).
   - ❌ **Do NOT re-introduce `ModVersionGuard` or Mojang-mapped `Class.forName(...)` checks** on any Minecraft class. (Note: `YaclScreenHelper.java:55-630` reflects into YACL classes `dev.isxander.yacl3.api.*`, which are not MC-obfuscated and are out of scope for this bugfix.)
   - ❌ **Do NOT change breeding, gestation, genetics, or GameRule registration logic** in `NaturalReproductionFabric.java`.
   - ❌ **Do NOT alter `1.21.11`, `26.1.2`, `26.2`, or `26.3` `dasik-library` dependency bounds** as part of this `1.20.1`/`1.21.1` ABI fix.
4. **✅ Definition of Done (Binary Verification Checklist)**:
   - [x] `Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/src/main/resources/fabric.mod.json` line 37 updated from `"dasik-library": ">=1.1.0+1.20.1"` to `">=1.4.5+1.20.1"` (or `">=1.5.0+1.20.1"` after checking whether `1.4.5` covers all called APIs).
   - [x] `Natural Reproduction v1.21.1/Natural Reproduction 1.21.1/src/main/resources/fabric.mod.json` line 37 updated from `"dasik-library": ">=1.1.0+1.21.1"` to `">=1.4.3+1.21.1"` (or `">=1.5.0+1.21.1"`).
   - [x] `gradle.properties` `dasik_library_version` bumped from `1.4.0+1.20.1` / `1.4.0+1.21.1` to the verified safe baseline (e.g. `1.5.0+1.20.1` / `1.5.0+1.21.1`) and `mod_version` bumped by 1 patch (`1.4.49+1.20.1` / `1.4.49+1.21.1`).
   - [x] Bytecode check via `javap` confirms zero `ModVersionGuard` / `checkClass` references and confirms `DynamicGameRuleManager.registerCategory(class_2960, class_2561)` resolves cleanly against `dasik-library-1.4.5+1.20.1-fabric.jar` and `1.5.0+1.20.1-fabric.jar`.
   - [x] `./gradlew.bat test build --no-daemon --console=plain` passes on both `1.20.1` and `1.21.1`, and release queue highlights prioritizing `1.4.49+1.20.1` over unpublished `1.4.44–1.4.48+1.20.1`.
   - [x] Community reporter `@fluo4473` (GitHub Issue #2) explicitly credited in `CHANGELOG.md` and `Doc/Develop/Changelogs/History.md`.

---

### ❓ 2. Problem Statement & User Impact
In [GitHub Issue #2](https://github.com/Rifaditya/DG-natural-reproduction/issues/2), `@fluo4473` tried multiple versions on **Minecraft 1.20.1 Fabric** (Prism Launcher, Windows 11, Java 17.0.15) and crashed on startup in all 4 attempts — hitting **two completely separate root causes**:

| Crash Log | Timestamp | `natural-reproduction` | `dasik-library` | Exact Fatal Exception |
| :--- | :--- | :--- | :--- | :--- |
| `crash-2026-11-05_22.02.31-client.txt` | `2026-11-05 22:02:31` | `1.4.37+1.20.1` | `1.4.0+1.20.1` | `ModVersionGuard.checkClass`: `Required Class: net.minecraft.world.entity.animal.Animal UNRESOLVED AT RUNTIME` (`NaturalReproductionFabric.java:97`) |
| `crash-2026-11-05_22.04.02-client.txt` | `2026-11-05 22:04:02` | `1.4.37+1.20.1` | `1.3.0+1.20.1` | Same `ModVersionGuard.checkClass` crash (`Animal` is `net.minecraft.class_1429` at Intermediary runtime) |
| `crash-2026-11-05_21.55.31-client.txt` | `2026-11-05 21:55:31` | `1.4.37+1.20.1` | `1.4.1+1.20.1` | `java.lang.NoSuchMethodError: 'net.fabricmc.fabric.api.gamerule.v1.CustomGameRuleCategory net.dasik.social.api.gamerule.DynamicGameRuleManager.registerCategory(net.minecraft.class_2960, net.minecraft.class_2561)'` at `NaturalReproductionFabric.<clinit>(NaturalReproductionFabric.java:31)` |
| `crash-2026-11-05_21.59.26-client.txt` | `2026-11-05 21:59:26` | `1.4.34+1.20.1` | `1.4.1+1.20.1` | Same `NoSuchMethodError` on `DynamicGameRuleManager.registerCategory` |

#### Verified `javap` Bytecode Audit of Archived `dasik-library` JARs
Inspected directly from `E:\Minecraft Project\minecraft-mod-release-hub\archives\Dasik Library`:

| `dasik-library` JAR (`1.20.1` & `1.21.1`) | `registerCategory` Overloads Present | Outcome with NR (`1.4.34`–`1.4.48`) |
| :--- | :--- | :--- |
| `1.4.0+1.20.1.jar` | 1x Fabric (`fabric...CustomGameRuleCategory`) | Links OK (NR `<=1.4.37` still hits `ModVersionGuard`) |
| **`1.4.1+1.20.1-fabric.jar`** | 1x Dasik (`net.dasik...CustomGameRuleCategory`) **ONLY** | **CRASH `NoSuchMethodError`** |
| **`1.4.2+1.20.1-fabric.jar`** (and `.jar`) | 1x Dasik **ONLY** | **CRASH `NoSuchMethodError`** |
| `1.4.3+1.20.1-fabric.jar` | 1x Dasik + 1x Fabric bridge | Links OK |
| **`1.4.4+1.20.1-fabric.jar`** | 1x Dasik + **2x DUPLICATE Fabric bridge** | **CRASH `ClassFormatError`** (fixed in `BL-DASIK-025`) |
| `1.4.5+1.20.1-fabric.jar` | 1x Dasik + 1x Fabric bridge | **Links OK** |
| `1.5.0+1.20.1-fabric.jar` | 1x Dasik + 1x Fabric bridge | **Links OK** |
| `1.4.0+1.21.1.jar` | 1x Fabric | Links OK |
| **`1.4.1+1.21.1-fabric.jar`** (and `.jar`) | 1x Dasik **ONLY** | **CRASH `NoSuchMethodError`** |
| **`1.4.2+1.21.1-fabric.jar`** (and `.jar`) | 1x Dasik **ONLY** | **CRASH `NoSuchMethodError`** |
| `1.4.3+1.21.1-fabric.jar` *(note `.jar` stub has 0!)* | 1x Dasik + 1x Fabric bridge | Links OK (prefer `>=1.4.5` / `>=1.5.0`) |
| `1.4.4` / `1.4.5` / `1.4.6+1.21.1-fabric.jar` | 1x Dasik + 1x Fabric bridge | **Links OK** |
| `1.4.0`–`1.4.5+1.21.11` | 1x vanilla `net.minecraft.class_5198` (`GameRuleCategory`) | Unaffected |

#### Verified `javap` Audit of Archived `natural-reproduction` JARs
- `natural-reproduction-1.4.37+1.20.1.jar`: calls `ModVersionGuard.checkClass:(Ljava/lang/String;Ljava/lang/String;)V` AND `DynamicGameRuleManager.registerCategory:(class_2960, class_2561)Lnet/fabricmc/fabric/api/gamerule/v1/CustomGameRuleCategory;`.
- `natural-reproduction-1.4.48+1.20.1.jar`: **zero** `ModVersionGuard` / `checkClass` calls (purged in `1.4.44+1.20.1`), **but STILL calls** the `fabric...CustomGameRuleCategory` overload AND **STILL declares** `"dasik-library": ">=1.1.0+1.20.1"`.
- **Release Queue Lag**: In `Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/RELEASE_QUEUE.md`, `1.4.44+1.20.1` through `1.4.48+1.20.1` are all `[ ]` unpublished locally (`1.4.43+1.20.1` is marked `[x]`), so public users on Modrinth/CurseForge are still installing broken `1.4.34`–`1.4.37` JARs!

---

### 🔬 3. Architectural Blueprint & Target Files
1. **`Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/src/main/resources/fabric.mod.json:37`**
   - Change `"dasik-library": ">=1.1.0+1.20.1"` to `"dasik-library": ">=1.4.5+1.20.1"` (verify whether `Natural Reproduction` `1.4.48+1.20.1` uses any `1.5.0` API; if migrating `registerCategory` callers to `net.dasik.social.api.gamerule.CustomGameRuleCategory`, pin `">=1.5.0+1.20.1"` — safer option is keeping Fabric return compatibility in bytecode OR migrating cleanly and requiring `>=1.5.0+1.20.1`).
2. **`Natural Reproduction v1.20.1/Natural Reproduction 1.20.1/gradle.properties`**
   - Update `dasik_library_version=1.4.0+1.20.1` -> `1.5.0+1.20.1` (check compile compat against `net.dasik.social.api.gamerule.DynamicGameRuleManager` — if `1.5.0` uses `net.dasik.social.api.gamerule.CustomGameRuleCategory` as the Java source return type, update imports in `NaturalReproductionFabric.java:11,29,34` AND set `fabric.mod.json` `"dasik-library": ">=1.4.5+1.20.1"` or `">=1.5.0+1.20.1"`).
   - Bump `mod_version=1.4.48+1.20.1` -> `1.4.49+1.20.1`.
3. **`Natural Reproduction v1.21.1/Natural Reproduction 1.21.1/src/main/resources/fabric.mod.json:37` & `gradle.properties`**
   - Change `"dasik-library": ">=1.1.0+1.21.1"` to `"dasik-library": ">=1.4.5+1.21.1"` (or `">=1.5.0+1.21.1"` if updating source imports), avoiding broken `1.4.1`/`1.4.2` and stub `1.4.3+1.21.1.jar`.
   - Bump `mod_version=1.4.48+1.21.1` -> `1.4.49+1.21.1`.
4. **Warning About Stale Root Copy**: `Natural Reproduction/src/main/java/...` and `Natural Reproduction/gradle.properties` (`1.4.49+26.3`) exist at the repo root alongside the 6 anchor folders. Do not confuse it with `Natural Reproduction v1.20.1/` or `v26.3/`.
5. **Cross-Repo Companion**: See [`BL-DASIK-030`](file:///e:/Minecraft%20Project/MC-DasikLibrary/tickets/BL-DASIK-030.md) for adding a Pillar 5 Fabric bridge ABI guard and flagging/yanking `1.4.1`/`1.4.2`/`1.4.4+1.20.1` and `1.4.1`/`1.4.2+1.21.1` on Modrinth/CurseForge.

---

### 🛡️ 4. Edge Cases & Failure Modes
- **Multi-loader `dasik-library` JAR version strings**: Verify Fabric Loader SemVer matching between `">=1.4.5+1.20.1"` and `dasik-library-1.5.0+1.20.1-fabric.jar`'s internal `fabric.mod.json` `version` field (`1.5.0+1.20.1` vs `+1.20.1-fabric`).
- **Source vs. Binary Compatibility on `CustomGameRuleCategory`**: Because `1.4.5+1.20.1` has BOTH `net.dasik.social.api.gamerule.CustomGameRuleCategory` (compile-time visible in Java) and bytecode-injected `net.fabricmc.fabric.api.gamerule.v1.CustomGameRuleCategory`, switching `gradle.properties` to `1.5.0+1.20.1` will require switching `NaturalReproductionFabric.java` import line 11 from `net.fabricmc.fabric.api.gamerule.v1.CustomGameRuleCategory` to `net.dasik.social.api.gamerule.CustomGameRuleCategory` **or** staying compiled against `1.4.0+1.20.1` while tightening `fabric.mod.json` runtime dependency to `">=1.4.5+1.20.1"`! Confirm which approach passes `./gradlew test build` cleanly.
- **Unpublished Release Queue**: Even after building `1.4.49+1.20.1`, `@fluo4473` will keep crashing until `1.4.49+1.20.1` is actually published on Modrinth/CurseForge (and `1.4.1`/`1.4.2`/`1.4.4+1.20.1` of `dasik-library` are warned/yanked).
- **1.20.1 `mod_version` vs `fabric.mod.json` license**: Note archived `1.4.48+1.20.1` still had `GPL-3.0-or-later`; current source is `DSRL-1.0` — new rebuild picks up `DSRL-1.0` cleanly.

---

### 🚀 5. Implementation Steps & 🏁 6. Verification Checklist
1. Check `dasik-library-1.5.0+1.20.1-fabric.jar` `fabric.mod.json` `version` field and whether `NaturalReproductionFabric.java` compiles cleanly with `CustomGameRuleCategory` import choice -> `javap` + inspect `fabric.mod.json`.
2. Update `fabric.mod.json` dependency floors in `v1.20.1` (`>=1.4.5+1.20.1` or `>=1.5.0+1.20.1`) and `v1.21.1` (`>=1.4.5+1.21.1` or `>=1.5.0+1.21.1`); bump patch versions to `1.4.49+1.20.1` / `1.4.49+1.21.1` -> review `git diff`.
3. Rebuild both anchors -> `./gradlew.bat test build --no-daemon --console=plain` (inside each anchor folder).
4. Verify compiled `natural-reproduction-1.4.49+1.20.1.jar` has zero `ModVersionGuard` calls and matching `registerCategory` descriptor against `dasik-library-1.4.5+1.20.1-fabric.jar` and `1.5.0+1.20.1-fabric.jar` -> `javap -c -p`.
5. Credit `@fluo4473` (GitHub Issue #2) in `CHANGELOG.md` and `Doc/Develop/Changelogs/History.md`, and flag `1.4.49+1.20.1` for priority release.

---

### 💬 7. GitHub Reply Drafts (Strictly Zero Emojis)
- **Pickup Reply Draft**:
  > Hi @fluo4473, thanks for uploading all four crash reports. They show two separate issues on 1.20.1:
  >
  > 1. With Dasik Library `1.3.0` / `1.4.0`, Natural Reproduction `1.4.37+1.20.1` hits an old `ModVersionGuard` class lookup crash (`net.minecraft.world.entity.animal.Animal`, which is obfuscated on 1.20.1). I already removed that guard in newer local builds (`1.4.44+1.20.1` and later), though they are still waiting in my release queue to go live.
  > 2. With Dasik Library `1.4.1+1.20.1` (and `1.4.2+1.20.1`), Dasik Library temporarily dropped the old Fabric `CustomGameRuleCategory` overload for `DynamicGameRuleManager.registerCategory`, causing the `NoSuchMethodError` (and `1.4.4+1.20.1` had a duplicate bridge method). That was fixed in Dasik Library `1.4.5+1.20.1` / `1.5.0+1.20.1`.
  >
  > As an immediate workaround right now: use Dasik Library `1.4.5+1.20.1` or `1.5.0+1.20.1` (avoid `1.4.1`, `1.4.2`, and `1.4.4`) once the `ModVersionGuard`-free build of Natural Reproduction is live. I have tracked the dependency floor fix as `[BL-NR-021]` so loaders prevent incompatible combinations automatically.
