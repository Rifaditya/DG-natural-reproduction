# Natural Reproduction - Version History

## [1.4.49+1.20.1 / 1.4.49+1.21.1] - 2026-12-19

### Fixed & Verified
- **[BL-NR-021] Fix `1.20.1` / `1.21.1` Startup Crash: Tighten `dasik-library` Dependency Floor & Ship `ModVersionGuard`-Free Builds (GitHub Issue #2)**:
  - **Community Credit**: Reported by `@fluo4473` (GitHub Issue #2, `2026-11-05`).
  - Tightened `src/main/resources/fabric.mod.json` `"dasik-library"` floor from `>=1.1.0+1.20.1` / `>=1.1.0+1.21.1` to `>=1.4.5+1.20.1` / `>=1.4.5+1.21.1`, rejecting broken `1.4.0`–`1.4.4` JARs (`NoSuchMethodError`, `ClassFormatError`, and empty `1.4.3+1.21.1.jar` stub).
  - Updated `gradle.properties` to `mod_version=1.4.49+1.20.1` / `1.4.49+1.21.1` and `dasik_library_version=1.5.0+1.20.1-fabric` / `1.5.0+1.21.1-fabric`.
  - Switched `NaturalReproductionFabric.java:11` from dropped `net.fabricmc.fabric.api.gamerule.v1.CustomGameRuleCategory` to `net.dasik.social.api.gamerule.CustomGameRuleCategory` so both source and bytecode bind directly to the native API across `1.4.5+` and `1.5.0+`.
  - Added Pillar 5 regression assertions (`testDasikLibraryDependencyFloor`, native `CustomGameRuleCategory` import check) and updated stale `GPLv3` test display/comment labels to `DSRL v1.0` in `NaturalReproductionSidednessContractTest.java`.
  - Added central `Archive Jar of all versions/MC 1.20.1` and `MC 1.21.1` copy step to `build.gradle` `archiveReleaseJar`.
  - Verified:
    - Gradle `./gradlew.bat test build --no-daemon --console=plain`: `68/68` passing on `1.20.1` and `68/68` passing on `1.21.1` (`0` failures/errors/skipped); Discord `#early-access-builds` uploaded both JARs (`129.2 KB` / `130.8 KB`, `0` failed).
    - Bytecode ABI audit: `0` `ModVersionGuard`/`checkClass` references; `44/44` `net/dasik/*` method and constructor references verified present in both `1.4.5` and `1.5.0` Fabric JARs on both anchors.
    - `verify_vanilla_join.py` Layer 1: PASS (`0/0`) on both JARs + `MC-DasikLibrary`; Layer 2 live packaged server boot: PASS (`PLAY`) on `1.20.1` (protocol `763`) and `1.21.1` (protocol `767`) with `dasik-library 1.5.0`. (Note: the `1.4.5` boot attempt reused a staging folder containing `1.5.0`, so `1.4.5` compatibility is backed by the `44/44` `javap` descriptor cross-check rather than isolated runtime boot.)
    - `code_auditor.py`: 0 findings introduced; pre-existing advisory on `AnimalDropScaleMixin.java:46` verified as a false positive (`applyScaleDropMultiplier` mutates `stack` in place).
    - Queued `- [ ] 1.4.49+1.20.1` and `- [ ] 1.4.49+1.21.1` in anchor-exclusive `RELEASE_QUEUE.md` files (not published live).

## [1.4.49+26.x] - 2026-11-26

### Fixed & Verified
- **[BL-NR-020] Fix `DasikSupportHelper.openKofi(Screen)` ABI Mismatch Across `26.x` Anchors (`26.1`, `26.2`, `26.3`, root)**:
  - Replaced obsolete `net.dasik.social.api.config.DasikSupportHelper.openKofi(screen)` invocations in `YaclScreenHelper.java` (`lines 638, 649` in `v26.1/2/3`, `602, 613` in root) with `net.dasik.social.api.client.gui.ClientSupportScreenHelper.openKofi(screen)`.
  - Updated `dasik_library_version=1.13.2` in `gradle.properties` and `"dasik-library": ">=1.11.2"` in `fabric.mod.json` across `v26.1`, `v26.2`, `v26.3`, and root (`[PAT-20261022-001]`).
  - Added `@Test testYaclScreenHelperKofiAbiParity()` in `NaturalReproductionSidednessContractTest.java` parsing `YaclScreenHelper.class` constant-pool `Methodref` and UTF-8 entries (`0` obsolete `DasikSupportHelper;openKofi(Screen)V` references, verified `ClientSupportScreenHelper;openKofi(Screen)V` invocation).
  - Verified 100% green test suites (`v26.1`: 68/68, `v26.2`: 71/71, `v26.3`: 68/68, root: 62/62), deployed `1.4.49+26.x` JARs across Local Archives, Release Hub, External Vault `D:\`, Discord `#early-access-builds`, and all 6 matching Modrinth profiles, clearing all `natural-reproduction` findings in `code_auditor.py --check-profiles`.

## [1.4.47+all] - 2026-10-30

### Added & Fixed
- **[BL-NR-012] Mod-Level Creature Mod Engine Isolation & AI Safeguards across all anchors (1.20.1, 1.21.1, 1.21.11, 26.1, 26.2, 26.3, root)**:
  - **Community Credit**: Reported by Discord user **Muqington** (resolving severe frame drops and broken breeding when running alongside third-party creature mods like Naturalist).
  - **Native Mod-Level Isolation**:
    - Re-engineered `AnimalHabitatHelper.isSpeciesReproductionAllowed` across all 6 version anchors to automatically return `false` for third-party modded entities (non-`minecraft` namespace) unless explicitly enabled via GameRule or included tags.
    - Updated `NaturalReproductionFabric.isSpeciesAllowed` to return `false` on fallback for unregistered species, eliminating the previous unsafe default-allow behavior.
  - **Zero Herd Pollution & Data-Driven Tag Whitelist**:
    - Injected `#natural-reproduction:herd_animals` (`herd_animals.json`) whitelist gating in `AnimalBreedingMixin.java`.
    - Whitelist strictly limits `FollowHerdLeaderGoal` to pastoral vanilla animals (Cows, Sheep, Pigs, Horses, Donkeys, Mules, Llamas, Trader Llamas, Camels, Goats).
    - Ambient, solitary, and third-party creature mobs (butterflies, birds, snakes, frogs, axolotls, turtles, etc.) never receive `FollowHerdLeaderGoal`, eliminating expensive 24-block bounding box scans.
    - Enforced legacy plural directory convention on MC 1.20.1 (`tags/entity_types/`) while using standard singular directory (`tags/entity_type/`) on 1.21.1 through 26.3.
  - **Native Breeding Preservation**:
    - Guarded `AnimalBreedingMixin.spawnChildFromBreeding` at `HEAD` and `TAIL`.
    - Unmanaged modded animals bypass gestation countdown and child cancellation, allowing native third-party mod breeding animations, particles, and custom baby logic to execute completely unhindered.
  - **Omni-Channel Configuration & Brigadier Command Suite**:
    - Added `ALLOW_MODDED_ANIMALS` (default `false`) and `MODDED_HERD_DYNAMICS` (default `false`) GameRules.
    - Exposed in Brigadier command suite via `/nr set allow_modded_animals <bool>` and `/nr set modded_herd_dynamics <bool>` with live synchronization.
    - Added interactive GUI controls to `YaclScreenHelper.java` under Herd Dynamics and Species categories.
  - **Automated 5-Pillar Verification Harness**:
    - Implemented `ModdedEntityIsolationTest.java` across all 6 version anchors asserting namespace fast-failing, herd whitelist filtering, opt-in toggles, gestation bypass, and tag precedence hierarchy.
    - Executed `./gradlew test` and `./gradlew build` with 100% green passing results across all 6 anchors (`1.20.1`, `1.21.1`, `1.21.11`, `26.1`, `26.2`, `26.3`).
  - **5-Point Universal Distribution**:
    - Compiled dedicated release JARs (`natural-reproduction-1.4.47+<mc>.jar`).
    - Deployed to subproject archives, root archive, central release hub (`minecraft-mod-release-hub\archives\Natural Reproduction\`), external vault (`D:\Minecraft Mod Archive Jars\Natural Reproduction\`), and Modrinth test profiles.

## [1.4.46+all] - 2026-10-29

### Added & Verified
- **[BL-NR-009] Migrate Command Suite to Universal Brigadier Command Framework across all anchors (1.20.1, 1.21.1, 1.21.11, 26.1, 26.2, 26.3, root)**:
  - Migrated monolithic command dispatching in `NaturalReproductionCommand.java` to DasikLibrary's centralized Universal Brigadier framework (`net.dasik.social.api.command.ModCommandDispatcher` & `UniversalCommandRegistry`).
  - Pre-bumped `dasik_library_version` dependency bounds across all anchors:
    - Modern Sovereign Anchors (`26.3`, `26.2`, `26.1`): `1.11.2`
    - Multi-Era Anchors (`1.21.11`, `1.21.1`, `1.20.1`): `1.4.0+<mc>`
  - Structured universal command hierarchy:
    - Root literal: `/naturalreproduction` with short alias `/nr`.
    - Standard framework subcommands: `help`, `status`, `get`, `set`, `reset`, `reload`.
    - Reactive GameRule Bridging: Bound all 19 core GameRules and 27 species toggles via `GameRuleCommandBridge` supporting 2-way live sync, saturated bounds arithmetic, and non-blocking warnings under the Freedom Over Anti-Crash policy.
    - Preserved domain-specific custom subcommands: `stats`, `trackerlogs` (alias `logs`), and `purge [caches|logs|all]`.
    - Attached `withStatusSupplier` dynamic status reporter and `withReloadAction` in-memory cache/configuration invalidation callback.
  - Sidedness & Initializer Modernization:
    - Updated `NaturalReproductionFabric.java` entrypoints across root and all 6 version anchors to invoke `NaturalReproductionCommand.init()`.
    - Purged redundant manual `CommandRegistrationCallback.EVENT` handlers and custom command reflection/formatting classes.
  - Multi-Era Permission Syntax Alignment:
    - Implemented Java lambda syntax (`source -> source.hasPermission(level)`) for `1.20.1` and `1.21.1` anchors to preempt `ERR-20261015-002` (Static Permission Predicate Backport Trap).
    - Preserved modern `Commands.hasPermission(level)` syntax on `1.21.11`, `26.1`, `26.2`, and `26.3`.
  - Pillar 3 Headless Brigadier Verification Harness:
    - Updated `NaturalReproductionCommandTest.java` across all 6 anchors asserting AST command nodes, suggestions/tab completion, bridge boundary clamping, and permission checks.
  - Verification & Distribution:
    - Passed 100% green headless unit test suites (`./gradlew test`) across all 6 anchors.
    - Compiled dedicated release JARs (`natural-reproduction-1.4.46+<mc>.jar`) with 5-point universal distribution (subproject archive, mod root archive, central release hub, external vault `D:\`, and launcher test profiles).
  - Git Commits:
    - `9f21376`: `feat(26.3): migrate command suite to Universal Brigadier framework [BL-NR-009]`
    - `ca96e18`: `feat(26.1/26.2): port command suite to Universal Brigadier framework in lockstep [BL-NR-009]`
    - `671a543`: `feat(1.20-1.21): port command suite to Universal Brigadier framework in lockstep [BL-NR-009]`

## [1.4.45+all] - 2026-10-29

### Added & Verified
- **[BL-NR-008] Adopt 5-Pillar Testing & Sidedness Verification Harness across all anchors (1.20.1, 1.21.1, 1.21.11, 26.1, 26.2, 26.3, root)**:
  - Implemented Pillar 5 Sidedness, Manifest & License Hygiene Contract Test Suite (`NaturalReproductionSidednessContractTest.java`) across project root and all 6 version anchors.
  - Enforced automated verification for:
    1. Exact single-line GPLv3 headers on Line 1 of 100% of `.java` files (`// Copyright (C) 2026 Dasik (Rifaditya) | GNU GPLv3`).
    2. Zero client package references (`net.minecraft.client.*`, `com.mojang.blaze3d.*`) in unguarded common source code.
    3. Zero client constant pool references in common bytecode.
    4. Verified purged `ModVersionGuard` and 0 `Class.forName` reflection calls in entrypoints.
    5. Validated `fabric.mod.json` declares universal environment (`"environment": "*"`) and complete entrypoints.
    6. Validated `natural-reproduction.mixins.json` mixin descriptors match existing Java source files.
  - Executed headless test suites passing 100% green (61/61 tests per anchor, 0 failures) across all 6 anchors.
  - Compiled dedicated release JARs (`natural-reproduction-1.4.45+<mc>.jar`) with 5-point universal distribution.

## [1.4.44+all] - 2026-10-12

### Fixed & Verified
- **[BL-NR-007] Purge ModVersionGuard String Reflection Runtime Crash across all anchors (1.20.1, 1.21.1, 1.21.11, 26.1, 26.2, 26.3, root)**:
  - **Root Cause**: `NaturalReproductionFabric.onInitialize()` invoked `ModVersionGuard.checkClass("Natural Reproduction", "net.minecraft.world.entity.animal.Animal")`. Because `Class.forName(String)` passed an unremapped string literal, the check threw `ClassNotFoundException` in Knot ClassLoader in production, triggering a fatal `RuntimeException` during initialization.
  - **Resolution**: Purged `ModVersionGuard.checkClass(...)` from `NaturalReproductionFabric.java` and deleted dead `ModVersionGuard.java` class files across all anchors (1.20.1, 1.21.1, 1.21.11, 26.1, 26.2, 26.3, root). Delegated environment validation to native `fabric.mod.json` metadata per the Anti-Unremapped-Reflection Law.
  - **Pre-Compile SemVer Bump**: Increment `mod_version` from `1.4.43` to `1.4.44` across all `gradle.properties` files.
  - **Verification**: Clean headless JUnit test and build passes (`./gradlew test build`) producing dedicated release JARs (`natural-reproduction-1.4.44+<mc>.jar`) across all 6 anchors.
  - **Commit Hashes**:
    - `7d6be9a`: `fix(1.20.1): purge unremapped ModVersionGuard reflection crash [BL-NR-007]`
    - `3f3cd18`: `fix(1.21.1): purge unremapped ModVersionGuard reflection crash [BL-NR-007]`
    - `93928ca`: `fix(1.21.11): purge unremapped ModVersionGuard reflection crash [BL-NR-007]`
    - `547062b`: `fix(26.x): purge unremapped ModVersionGuard reflection crash [BL-NR-007]`

## [1.4.43+all] - 2026-09-29

### Added & Verified
- **[BL-NR-006e] Steps 2 & 3: Fabric Loom GameTest In-World Lifecycle & Multi-Era Anchor Porting**:
  - Implemented Pillar 4 In-Engine GameTest Suite (`NaturalReproductionGameTests.java`) across all 6 Minecraft version anchors: `26.3`, `26.2`, `26.1`, `1.21.11`, `1.21.1`, and `1.20.1`.
  - Configured `testDensityCapSuppression`: asserts that when local species population meets or exceeds `reproductionDensityCap`, natural breeding is suppressed.
  - Configured `testCrowdedPenStunting`: asserts that offspring born in overcrowded conditions experience gradual stunting with strict clamping to `0.10x` physical floor.
  - Configured `testSpaciousPastureRecovery`: asserts that offspring born in spacious, enriched pastures (with hay bales and water cauldrons) receive scale recovery boosts up to `1.20x` maximum ceiling.
  - Configured `loom.runs.gametest` and helper task `task gametest(dependsOn: 'runGametest')` across all subproject `build.gradle` files using Gradle 9.3 layout API.
  - Registered `"fabric-gametest"` entrypoints in all subproject `fabric.mod.json` manifests.
  - Executed automated headless JUnit test suites (`./gradlew test`) passing 100% (55/55 tests) across all 6 anchor directories and repository root.
  - Executed distribution builds (`./gradlew build`) producing dedicated tagged JARs (`natural-reproduction-1.4.43+<mc>.jar`).
  - Completed Multi-Tier 4-Point Distribution across Subproject Archives, Mod Root Archive, Central Hub Archive (`minecraft-mod-release-hub/archives/Natural Reproduction/`), Modrinth profiles, and Vault `D:\`.
  - Upgraded Master Release Queue Lead SemVer to `1.4.43`.

## [1.4.42+26.3] - 2026-09-29

### Added & Verified
- **[BL-NR-006e] Step 1: Toolchain Alignment, Loom GameTest Run & Entrypoint Infrastructure**:
  - Resolved MC 26.3 `CommandSourceStack` constructor mismatch in `NaturalReproductionCommandTest.java` updating to modern 7-argument signature.
  - Added `loom.runs.gametest` configuration and Gradle `gametest` task in MC 26.3 `build.gradle` using Gradle 9.3 `project.layout.buildDirectory.get()` API.
  - Declared `"fabric-gametest"` entrypoint in `fabric.mod.json` for modern lead anchor.
  - Verified `./gradlew test` passes 55/55 tests cleanly in MC 26.3.

## [1.4.41+all] - 2026-09-28

### Added & Verified
- **[BL-NR-006d] Steps 1-3: Zero-Mock Headless Brigadier Command Suite & Parity Rollout**:
  - Implemented comprehensive Brigadier command suite (`NaturalReproductionCommand.java`) and zero-mock headless JUnit assertions (`NaturalReproductionCommandTest.java`) across all 6 anchors.
  - Added short alias `/nr` and standard commands: `help`, `status`, `stats`, `get`, `set`, `reset`, `reload`, `purge [caches|logs|all]`, `trackerlogs`.
  - Enforced permission scoping: Level 0 read-only queries, Level 2 mutating admin actions.
  - Distributed release JARs `natural-reproduction-1.4.41+<mc>.jar` across all archives.

## [1.4.40+all] - 2026-09-28

### Added & Verified
- **[BL-NR-006c] Step 3: Multi-Era Anchor Porting, Parity Sync & Verification**:
  - Ported and synchronized `SpatialCacheConcurrencyTest.java` across all 6 active Minecraft version anchors: `1.20.1`, `1.21.1`, `1.21.11`, `26.1`, `26.2`, and `26.3`.
  - Enforced Java 17 compatibility and universal portability across all anchors with dedicated license headers and anchor verification comments.
  - Executed automated headless JUnit 5 test suites (`./gradlew test`) passing 100% across all 6 anchor directories and repository root:
    - 50-thread concurrent spatial cache blast (50,000 total operations under `CountDownLatch` barrier).
    - Deterministic herd leader concurrent election (20 worker threads, alpha selection with ID tie-breaking).
    - Concurrent pasture enrichment cache lookups and 64-bit composite coordinate packing/unpacking.
    - 3-way asymmetric stress testing pitting 20 readers, 20 writers, and 10 eviction threads against concurrent `removeIf` sweeps with zero `ConcurrentModificationException`.
    - Concurrent TTL expiration boundary assertions (`currentTime == expiryTime`) across 500 pre-populated entries.
  - Executed clean distribution builds (`./gradlew build`) generating dedicated tagged JARs (`natural-reproduction-1.4.40+<mc>.jar`).
  - Successfully verified Multi-Tier 4-Point Distribution across Subproject Archives, Mod Root Archive, Central Hub Archive (`minecraft-mod-release-hub/archives/Natural Reproduction/`), and External Vault `D:\`.
  - Synchronized subproject `CHANGELOG.md` and `RELEASE_QUEUE.md` adhering to the Multi-Version Subproject Changelog & Queue Segregation Law.
  - Upgraded Master Release Queue Lead SemVer to `1.4.40`.

## [1.4.39+26.3] - 2026-09-28

### Added & Verified
- **[BL-NR-006c] Step 2: Concurrent TTL Eviction & Purge Race Condition Stress Test**:
  - Implemented 3-way asymmetric concurrency blast in headless unit test suite (`SpatialCacheConcurrencyTest`) pitting 20 reader threads, 20 writer threads, and 10 eviction threads against spatial density and pasture caches.
  - Executed 50,000 total high-churn operations with simultaneous `entrySet().removeIf(...)`, `purgeExpired(now)`, and `clearCaches()`.
  - Verified 100% thread safety with zero `ConcurrentModificationException`, zero deadlocks, and clean termination.
  - Asserted exact boundary condition behavior where `currentTime == expiryTime` across 500 pre-populated entries.
  - Compiled release JAR `natural-reproduction-1.4.39+26.3.jar` and distributed across Local Archive, Central Hub Archive, and Vault `D:\`.

## [1.4.38+26.3] - 2026-09-28

### Added & Verified
- **[BL-NR-006c] Step 1: 50-Thread Concurrent Insertion & Query Load Simulator**:
  - Implemented headless multi-threaded unit test suite (`SpatialCacheConcurrencyTest`) dispatching 50 concurrent worker threads via dual-latch synchronization (`CountDownLatch`).
  - Executed 50,000 spatial cache operations simulating high-contention chunk density queries, cache insertions, and TTL eviction passes.
  - Asserted deterministic herd leader election across 20 threads with entity ID tie-breaking consistency.
  - Multi-threaded pasture enrichment lookups and caching asserting bit-level integrity across 64-bit packed chunk coordinates.
  - Compiled release JAR `natural-reproduction-1.4.38+26.3.jar` and distributed across Local Archive, Central Hub Archive, and Vault `D:\`.

## [1.4.37+all] - 2026-09-28

### Added & Verified
- **[BL-NR-006b] Step 3: Multi-Era Anchor Porting, Parity Sync & Verification**:
  - Ported and synchronized `StuntingFuzzTest.java` across all 6 active Minecraft version anchors: `1.20.1`, `1.21.1`, `1.21.11`, `26.1`, `26.2`, and `26.3`.
  - Enforced Java 17 compatibility and universal portability across all anchors with dedicated license headers and anchor verification comments.
  - Executed automated headless JUnit 5 test suites (`./gradlew test`) passing 100% across all 6 anchor directories and repository root:
    - Continuous overcrowding stunting penalties, monotonic non-increasing curve [0.20f, 0.95f], and saturation floor (0.20f).
    - Spacious pasture recovery scale boost (+15%) with strict ceiling clamping at 1.20f.
    - Negative density exploit protection and confinement scale bounds [0.10f, 1.20f].
    - 10,000-iteration chaos property fuzzing (`0xDA51CL` seed determinism) injecting NaN, +/-Infinity, astronomical floats, and negative densities with zero exception leaks and saturated clamping.
  - Executed clean distribution builds (`./gradlew build`) generating dedicated tagged JARs (`natural-reproduction-1.4.37+<mc>.jar`).
  - Successfully verified Multi-Tier 4-Point Distribution across Subproject Archives, Mod Root Archive, Central Hub Archive (`minecraft-mod-release-hub/archives/Natural Reproduction/`), and External Vault `D:\`.
  - Synchronized subproject `CHANGELOG.md` and `RELEASE_QUEUE.md` adhering to the Multi-Version Subproject Changelog & Queue Segregation Law.
  - Upgraded Master Release Queue Lead SemVer to `1.4.37`.

## [1.4.36+26.3] - 2026-09-28

### Added & Verified
- **[BL-NR-006b] Step 2: 10,000-Iteration Chaos Property Fuzzing Engine**:
  - Implemented high-volume pseudo-random property fuzzing (`0xDA51CL` seed determinism) injecting 10,000 numerical edge cases into the scale calculation pipeline.
  - Verified non-crashing fallback resilience and zero NaN/Infinity leaks across raw scale inputs, entity density counts (-1000 to 200), and dynamic bounds.
  - Validated saturated scale clamping within technical bounds [0.05f, 2.0f] for astronomical floats (`±1e38f`, `Float.MAX_VALUE`), subnormal floats (`Float.MIN_VALUE`, `±0.0f`), and arithmetic overflows.
  - Added targeted assertions for direct NaN injection, infinite scale injection (+/-Infinity), and astronomical overflow protection.
  - Compiled release JAR `natural-reproduction-1.4.36+26.3.jar` and distributed across Local Archive, Central Hub Archive, and Vault `D:\`.

## [1.4.35+26.3] - 2026-09-28

### Added & Verified
- **[BL-NR-006b] Step 1: Continuous Overcrowding Stunting & Pasture Recovery Suite**:
  - Implemented deterministic unit assertions verifying smooth continuous overcrowding stunting curve and non-increasing monotonicity across densities 0 to 100.
  - Verified severe overcrowding saturation floor (0.20f) for counts >= 15.
  - Verified spacious pasture recovery ceiling clamping (+15% boost clamped cleanly at 1.20f maxAllowed).
  - Verified negative density exploit protection ensuring negative counts clamp safely to count 0 (0.95f multiplier).
  - Compiled release JAR `natural-reproduction-1.4.35+26.3.jar` and distributed across Local Archive, Central Hub Archive, and Vault `D:\`.

## [1.4.34+all] - 2026-09-28

### Added & Verified
- **[BL-NR-006a] Step 3: Multi-Era Anchor Porting, Parity Sync & Verification**:
  - Ported and synchronized `LineageGeneticsTest.java` across all 6 active Minecraft version anchors: `1.20.1`, `1.21.1`, `1.21.11`, `26.1`, `26.2`, and `26.3`.
  - Enforced Java 17 compatibility and universal portability across all anchors by implementing unified static `clamp(...)` helper methods.
  - Executed automated headless JUnit 5 test suites (`./gradlew test`) passing 100% across all 6 anchor directories and repository root.
  - Executed clean distribution builds (`./gradlew build`) generating dedicated tagged JARs (`natural-reproduction-1.4.34+<mc>.jar`).
  - Successfully verified Multi-Tier 4-Point Distribution across Subproject Archives, Mod Root Archive, Central Hub Archive (`minecraft-mod-release-hub/archives/Natural Reproduction/`), and External Vault `D:\`.
  - Synchronized subproject `CHANGELOG.md` and `RELEASE_QUEUE.md` adhering to the Multi-Version Subproject Changelog & Queue Segregation Law.

## [1.4.33+26.3] - 2026-09-28

### Added & Verified
- **[BL-NR-006a] Step 2: Drop Degradation & Pedigree Codec Serialization Determinism Tests**:
  - Implemented headless assertions for Tier 3/4 prime meat drop conversion (50% rotten flesh, 50% bone, preserving drop quantity with floor 1).
  - Implemented 75% secondary yield suppression tests (`Math.max(1, count / 4)`) for leather, wool, feathers, and rabbit hides on degraded stock.
  - Implemented deterministic roundtrip serialization assertions for `nr_father:<UUID>` entity pedigree tags including null-safety and malformed string resilience.
  - Implemented deterministic encode/decode assertions for `MockGeneticsRecord` with parent UUIDs, boolean inbred/active flags, and trait maps.
  - Compiled release JAR `natural-reproduction-1.4.33+26.3.jar` and distributed across Local Archive, Central Hub Archive, and Vault `D:\`.

## [1.4.32+26.3] - 2026-09-28

### Added & Verified
- **[BL-NR-006a] Step 1: 3-Generation Pedigree Kinship & Inbreeding Tier Progression Engine Tests**:
  - Implemented headless JUnit 5 suite in `src/test/java/net/vanillaoutsider/naturalreproduction/LineageGeneticsTest.java` (and synced to `Natural Reproduction v26.3`).
  - Added deterministic assertions for 3-generation pedigree ancestry matching across Tier 0 (Diverse), Tier 1 (Moderate), Tier 2 (Severe), and Tier 3 (Extreme).
  - Validated inbreeding tier step-up progression: $\text{tier} = \text{clamp}(\max(p_1, p_2) + 1, 1, 4)$.
  - Validated gradual generational dilution: $\text{tier} = \max(0, \max(p_1, p_2) - 1)$.
  - Validated hybrid vigor heterosis recovery bonus (+15% scale boost for clean outcrosses from degraded lineage stock).
  - Validated multi-generational scale stunting and movement speed penalties across all tiers.
  - Validated cyclic pedigree graph loop recursion safety and self-breeding prevention.
  - Successfully verified all tests and built release JAR with triple-archive distribution.

### Changed
- **Documentation, Wiki & Player Guide Synchronization**: Completely updated and verified encyclopedic wiki pages, player guides, storefront descriptions, and configuration references across all channels:
  - **Scale Bounds & Genetics**: Documented the organic `0.80x`–`0.95x` wild spawn roll, `0.95x` normal baseline, `0.10x` minimum floor, and `1.20x` maximum ceiling.
  - **Dynamic Drop Rate Formulas**: Documented the continuous mathematical drop curve centered at `normal_scale` (+50% bonus at `1.20x`, 0% at `0.10x`, and empty item entity cancellation).
  - **Confinement & Pasture Recovery**: Updated mathematical degradation tables, continuous crowding penalty step, and spacious pasture recovery boost (+15% per generation).
  - **Platform Storefronts**: Synchronized Modrinth Markdown and CurseForge HTML description documents and GameRules master tables.

## [1.4.20+26.2] - 2026-09-03

### Changed
- **Harmonized Scale Bounds Synchronization**: Replaced legacy static scale bounds with dynamic queries to `natural-reproduction:min_scale` (`0.10x` default) and `natural-reproduction:max_scale` (`1.20x` default) across all breeding subsystems:
  - **Cramped Space Stunting**: Tight feedlots and pit holes now stunt runts down to the true floor (`0.10x`).
  - **Spacious Pasture Recovery**: Restores stunted genetics up to the live `max_scale` ceiling (`1.20x`).
  - **Pasture Enrichment & Prenatal Gestation**: Enriched feeding troughs and prenatal pasture vitality clamp between live `min_scale` and `max_scale`.
  - **Inbreeding Lineage Degradation**: Lethal collapse (Tier 4) drops to live `min_scale` (`0.10x`), and Hybrid Vigor outcrossing respects live `max_scale` (`1.20x`).
  - **Biome Genetics Quality Boost**: Native biome quality boost clamps dynamically between `min_scale` and `max_scale`.

## [1.4.19+26.2] - 2026-09-03

### Changed
- **Dynamic Gradual Drop Scaling**: Overhauled animal harvest drops to dynamically scale relative to active GameRules (`normal_scale`, `min_scale`, and `max_scale`).
  - Baseline animals (`0.95x` scale) yield standard 100% drops.
  - Large animals scale smoothly up to a **+50% bonus drop** at the highest scale (`1.20x`).
  - Small / stunted animals scale smoothly down to **0% drops** at the lowest scale (`0.10x`).
- **Zero-Drop Entity Cancellation**: Added empty item stack cancellation in `AnimalDropScaleMixin`, cleanly preventing empty drop entities when severely stunted runts die.

## [1.4.18+26.2] - 2026-09-03

### Changed
- **Wild Spawn Scale Rebalance**: Tightened initial wild animal scale rolls to `0.80x` – `0.95x`, preventing newly spawned wild animals from rolling excessively large sizes.
- **Scale GameRule Boundary Tuning**: Updated `natural-reproduction:min_scale` default from `50` to `10` (`0.10x`) and `natural-reproduction:max_scale` default from `130` to `120` (`1.20x`).

### Added
- **Normal Scale GameRule (`natural-reproduction:normal_scale`)**: Registered new integer GameRule defaulting to `95` (`0.95x`) defining the standard baseline animal scale.
- **YACL Configuration Sliders**: Added GUI slider for Normal Scale (50%–150%) and updated sliders for Min Scale (5%–100%) and Max Scale (100%–200%).
- **Brigadier Command Expansion**: Integrated `normal_scale` into `/naturalreproduction get`, `set`, `status`, and `reset`.
- **11-Language Localization**: Full translation coverage for `normal_scale` across all 11 supported languages.

## [1.4.6+26.2] - 2026-08-17

### Added & Optimized
- **Zero-Allocation Spatial Partitioning & High-Mob Density Throttling (`[BL-NR-005]`)**:
  - *Staggered 100-Tick (5-second) Modulo*: Distributed autonomous livestock breeding checks across tick cycles (`(id + gameTime) % 100 == 0`) with proportional probability scaling (`rate / 100`), reducing server AI check overhead by over 95%.
  - *Fast-Fail Probability Ordering*: Random reproduction chance is rolled before any block or entity scans occur, skipping 99.9% of heavy world interactions in constant $O(1)$ time.
  - *SpatialBreedingCacheHelper*: Created single-purpose spatial cache managing sub-chunk entity density counts (100-tick TTL) and pasture enrichment evaluation (200-tick TTL), eliminating redundant bounding-box entity scans and block state iterations across neighboring livestock.
  - *Compact Pasture Scan Bounds*: Optimized pasture scanning bounding box from 25x9x25 down to a compact 17x7x17 enclosure radius ($2,023$ blocks).
- **Better Dogs Synergy & Tamed Pet Protection (`AnimalBreedingMixin`)**:
  - *Tamed Animals Autonomous Breeding Exemption*: Tamed dogs and pets never breed autonomously in the wild without explicit player interaction.
  - *Instant Vanilla Birth Delivery*: Manual breeding of tamed dogs immediately delivers vanilla/Better Dogs litters (1–4 pups, personality DNA, scale alleles) with zero forced gestation delays.
  - *Herd Flocking Scoping*: Restricted `FollowHerdLeaderGoal` strictly to pastoral livestock, allowing Better Dogs pack alpha leadership (`WildWolfFollowLeaderGoal`) to operate exclusively on wolves.
- **Cooperative Herd Leader Caching (`HerdSocialHelper`)**: Implemented spatial chunk caching (`LEADER_CACHE`) caching elected Alpha leaders for 10 seconds (200 ticks), eliminating hundreds of redundant 24-block bounding box queries per second across loaded chunks.

## [1.4.5+26.2] - 2026-08-17

### Fixed
- **Startup Mixin Transformation Crash (`AnimalBreedingMixin`)**: Fixed game startup crash (`InvalidMixinException`) caused by attempting to `@Shadow protected GoalSelector goalSelector` on `Animal.class`. Made `AnimalBreedingMixin` extend `AgeableMob` directly, allowing `goalSelector` to be resolved cleanly via native Java superclass inheritance without `@Shadow`.

## [1.4.4+26.2] - 2026-08-15 [BROKEN / CRASHED ON STARTUP]

> **Post-Mortem / Crash Notice**: Failed during game bootstrap with `InvalidMixinException: @Shadow field goalSelector was not located in the target class net.minecraft.world.entity.animal.Animal` due to shadowing inherited `Mob.class` field on subclass mixin. Superseded by `1.4.5+26.2`.

### Added
- **Herd Social Cohesion, Alpha Leadership & Flock Movement AI**: Introduced emergent group dynamics and synchronized pastoral routines:
  - *Dynamic Alpha Leader Election*: In pastures with 3+ same-species animals, the largest/oldest mature animal is dynamically elected as the Alpha Leader based on scale genetics.
  - *Follow Herd Leader AI Goal*: Herd followers maintain an organic 5–16 block soft grazing perimeter behind their Alpha, creating natural pastoral formations without unnatural clumping.
  - *Diurnal Schedule Cohesion*: Leaders steer grazing towards water troughs and shade at midday, and cluster the herd near barn shelter/fences at dusk to rest and protect calves.
  - *Predator Alarm & Synchronized Stampede*: When any herd member is damaged by predators or players, an alert distress sound triggers a 5-second coordinated stampede flight for all nearby herd members within 16 blocks.
- **HerdSocialHelper**: Created single-purpose helper class managing leader elections, flocking bounds, diurnal schedule checks, and stampede alarm broadcasts.
- **FollowHerdLeaderGoal**: Created custom AI goal attached to livestock entities for organic pastoral flocking.
- **Dedicated GameRules**: Registered `natural-reproduction:herd_dynamics` (Boolean, default `true`) and `natural-reproduction:herd_stampede` (Boolean, default `true`), integrated into `/gamerule`, `/naturalreproduction` command suite, and YACL screen.

## [1.4.3+26.2] - 2026-08-15

### Added
- **Dedicated Chicken Reproduction & Fertilized Egg System**: Completely separated chicken periodic unfertilized egg laying from active reproduction mechanics:
  - *Player Manual Breeding*: Delivering seeds manually instantly hatches a baby chick directly between parents.
  - *Autonomous Natural Breeding*: Rolls 50/50 between spawning an immediate baby chick or laying a guaranteed-hatch **Fertilized Egg** item.
  - *Fertilized Egg Mechanics*: Thrown Fertilized Eggs have a 100% guaranteed baby chick hatch rate for player throws and a configurable 75% hatch rate when fired from Dispensers, inheriting parental genetics. Fertilized eggs cleanly stack up to 16 with other fertilized eggs only.
  - *Infertile Regular Eggs*: Ordinary passive chicken eggs have their thrown hatch rate reduced to a 1-in-64 rare miracle chance.
- **ChickenEggHelper**: Created single-purpose helper class managing fertilized egg item creation, CustomData tagging, and impact hatching calculations.
- **ThrownEggMixin**: Intercepted egg projectile impact to apply guaranteed fertilized chick hatching and infertile egg reduction.
- **Dedicated GameRules**: Registered `natural-reproduction:fertilized_chicken_eggs` (Boolean, default `true`), `natural-reproduction:chicken_infertile_regular_eggs` (Boolean, default `true`), and `natural-reproduction:dispenser_egg_hatch_chance` (Integer, default `75`%), integrated into `/gamerule`, `/naturalreproduction` command suite, and YACL screen.

## [1.4.2+26.2] - 2026-08-15

### Added
- **Autonomous Gestation Timers & Prenatal Pasture Vitality**: Introduced dynamic pregnancy countdowns and prenatal nutrition mechanics:
  - *Pregnancy Countdown*: Breeding enters mothers into active gestation (default `24000` ticks = 1 in-game day), emitting occasional warmth particles (`HAPPY_VILLAGER` / `HEART`) and preventing immediate repeat breeding.
  - *Dynamic Prenatal Pasture Care*: Mothers spending their pregnancy in enriched pastures deliver calves with the **"Prenatal Vitality"** trait (+15% max HP, +10% movement speed, +10% scale recovery up to 1.30x).
  - *Native Egg Laying Synergy*: Oviparous species lay native egg blocks upon completing gestation (Frogs lay `Blocks.FROGSPAWN`, Turtles lay `Blocks.TURTLE_EGG`, Sniffers lay `Blocks.SNIFFER_EGG`, Chickens lay eggs).
- **AnimalGestationHelper**: Created single-purpose utility class managing gestation countdowns, prenatal enrichment checks, and egg delivery.
- **Dedicated GameRules**: Registered `natural-reproduction:gestation_period` (Boolean, default `true`), `natural-reproduction:manual_gestation` (Boolean, default `true`), and `natural-reproduction:gestation_duration` (Integer, default `24000` ticks), integrated into `/gamerule`, `/naturalreproduction` command suite, and YACL screen.

## [1.4.1+26.2] - 2026-08-15

### Added
- **Pasture Enrichment, Rotational Grazing & Feeding Trough Dynamics**: Implemented complete pasture enrichment and overgrazing mechanics using strictly vanilla interactive blocks and native particle effects:
  - *Multi-Structure Pasture Enrichment*: Automatically detects vanilla feeding troughs (water cauldrons, composters with compost/crops), hay reserves (`Blocks.HAY_BLOCK`), natural water sources, and barn ceiling weather shelters within 16 blocks.
  - *Well-Nourished Livestock State*: Living in enriched pastures grants herds +25% faster autonomous breeding check intervals, +10% offspring scale recovery (up to 1.30x max), and periodic golden `ParticleTypes.WAX_ON` sparkle particles.
  - *Dynamic Overgrazing Terrain Wear*: Dense herds (5+ animals in an 8-block area) grazing without pasture rotation dynamically convert grass blocks into `Blocks.DIRT` (or `Blocks.COARSE_DIRT` for 8+ crowding), requiring pasture rotation to keep foraging grounds fertile.
- **AnimalPastureHelper**: Created single-purpose helper class managing pasture enrichment evaluation, overhead barn shelter scanning, overgrazing wear, and well-nourished sparkle effects.
- **Dedicated GameRules**: Registered `natural-reproduction:pasture_enrichment` (Boolean, default `true`) and `natural-reproduction:overgrazing` (Boolean, default `true`), integrated into `/gamerule`, `/naturalreproduction` command suite, and YACL screen.

## [1.4.0+26.2] - 2026-08-15

### Added
- **Multi-Generational Inbreeding Lineage Degradation & Lethal Collapse**: Added 5-tier inbreeding degradation (Tiers 0 to 4):
  - *Tier 0 (Wild / Diverse)*: Full genetic potential, normal breeding.
  - *Tier 1 (Mild Inbreeding)*: -10% scale stunting, -2 HP, birth smoke puff.
  - *Tier 2 (Moderate Inbreeding)*: -25% scale stunting, -20% movement speed, -4 HP, slower walking.
  - *Tier 3 (Severe Degradation)*: Miniature 0.35x scale, -50% HP, -30% speed, black squid ink particles. 100% prime meat drops (beef, pork, mutton, chicken, rabbit) convert to Rotten Flesh & Bones; secondary yields (leather, wool) reduced by 75%.
  - *Tier 4 (Lethal Genetic Collapse)*: Terminal inbreeding failure. Offspring suffers 1 damage per second continuously until death, emitting persistent distress smoke and squid ink particles.
- **Gradual Generational Dilution & Hybrid Vigor**: Outcrossing degraded livestock with unrelated wild stock steps down the inbreeding tier by 1 level per generation (Tier 4 -> 3 -> 2 -> 1 -> 0). Reaching Tier 0 via outcrossing awards +15% Hybrid Vigor to offspring scale and vitality.
- **AnimalLineageHelper**: Created dedicated single-purpose utility class managing lineage tier calculations, dilution step-down, attribute penalties, and lethal collapse damage ticks.
- **Inbreeding Degradation GameRule**: Registered `natural-reproduction:inbreeding_degradation` (Boolean, default `true`), integrated into `/gamerule`, `/naturalreproduction` command suite, and YACL GUI.

## [1.3.4+26.2] - 2026-08-08

### Enhanced & Added
- **Dual Structural Confinement & Local Density Crowding Penalty**: Updated `AnimalCrampedSpaceHelper` so the crowding penalty takes effect both in small structural pens/pits AND in large open pastures (e.g. 100x100 pens) whenever local mob crowding is high (`extraLocalCount >= 3`).

## [1.3.3+26.2] - 2026-08-08

### Changed & Refactored
- **Smooth Gradual Cramped Space Penalty**: Refactored `AnimalCrampedSpaceHelper` to replace discrete tier steps with a smooth continuous density formula (`penaltyMultiplier = Math.max(0.95 - extraLocalCount * 0.05, 0.40)`). Every extra crowding animal in a confined pen now causes a smooth, incremental 5% scale reduction per entity instead of sudden cliff drops.

## [1.3.2+26.2] - 2026-08-08

### Changed & Updated
- **Minimum DasikLibrary Requirement Bump**: Updated minimum `dasik-library` dependency bound in `fabric.mod.json` to `">=1.8.15"` and updated `gradle.properties` to `dasik_library_version=1.8.15`.
- **Platform Pages & Docs Sync**: Updated `README.md`, `description_curseforge.html`, and `description_modrinth.md` to reflect `DasikLibrary >= 1.8.15` minimum requirement and the 27 per-species GameRule toggles.

## [1.3.1+26.2] - 2026-08-08

### Added
- **27 Per-Species GameRule Toggles & Dedicated Category**: Registered 27 individual per-species GameRules under `natural_reproduction_species` category (`§lNatural Reproduction - Species Toggles`). Added O(1) runtime evaluation in `AnimalHabitatHelper`, updated `/naturalreproduction` command suite, and added a dedicated tab in YACL config screen.

## [1.2.0+26.2] - 2026-08-02

### Added
- **Variant-Specific Environmental Habitat Triggers**: Updated `AnimalHabitatHelper` to inspect entity variant skin data (DataComponents / getters) for Wolves, Frogs, Rabbits, and Foxes to require variant-tailored habitat blocks (e.g. Snowy Wolves need snow/ice; Gold Rabbits need sand/cactus).

## [1.1.0+26.2] - 2026-08-02

### Added
- **Biome Climate Fertility Boost & Variant Skin Adaptation**: Added `AnimalBiomeHelper` handling native biome detection (2x breeding speed & +15% quality) and entity variant skin setting (`WolfVariants`, `FrogVariant`, `Rabbit.Variant`).
- **GameRules**: Added `natural-reproduction:biome_fertility` and `natural-reproduction:biome_variants` GameRules.

## [1.0.9+26.2] - 2026-08-02

### Polished & Enhanced
- **Command Suite Sync**: Updated `NaturalReproductionCommand` for full 5 GameRule coverage (`enabled`, `density_cap`, `rate`, `scale_drops`, `cramped_space_penalty`).
- **Particle Feedback**: Added `ANGRY_VILLAGER`/`SMOKE` for cramped stunting and `HAPPY_VILLAGER` for spacious pasture recovery.

## [1.0.8+26.2] - 2026-08-02

### Changed & Relocated
- **Collection Relocation**: Moved repository to `E:\Minecraft Project\Delayed Gratification Collection\Natural Reproduction` and moved concept spec to `Doc/Concept/DG/concept_natural_reproduction.md`.

## [1.0.7+26.2] - 2026-08-02

### Fixed & Refactored
- **Data-Driven Universal Animal Registration**: Registered `GeneticsConfig` for all 25+ vanilla animal species in `EntityGeneticsRegistry`.
- **Attribute Identifier Shift**: Updated scale attribute ID from `minecraft:generic.scale` to `minecraft:scale`.

## [1.0.6+26.2] - 2026-08-02

### Added
- **Confinement & Recovery Loop**: Added `AnimalCrampedSpaceHelper` implementing cramped 4x4 pen size stunting (-75% scale down to 0.25x) and spacious pasture size recovery (+30% scale boost per generation).
- **GameRule**: Added `natural-reproduction:cramped_space_penalty` (default `true`) and YACL configuration toggle.

## [1.0.5+26.2] - 2026-08-02

### Added
- **Scale Drop Multiplier**: Implemented `AnimalDropHelper` and `AnimalDropScaleMixin` to dynamically scale item drop yield based on animal body scale.
- **GameRule**: Added `natural-reproduction:scale_drops` (default `true`) and YACL configuration option.

## [1.0.4+26.2] - 2026-08-02

### Added
- **Universal Species Triggers**: Added habitat validation for all vanilla animal species (Canines, Felines, Equines, Camelids, Amphibians, Bears, Bees, Nether animals, Sniffers, Armadillos, Goats).
- **AnimalHabitatHelper**: Extracted habitat scan predicate matching from `AnimalBreedingMixin` into `AnimalHabitatHelper`.

## [1.0.3+26.2] - 2026-08-02

### Fixed
- **Mixin Prefix**: Renamed `AnimalBreedingMixin` helper to `naturalreproduction$hasEnvironmentalBreedingConditions`.
- **JDK Path**: Fixed `org.gradle.java.home=E:/JDK25` in `gradle.properties`.
- **Verification Headers**: Added `// Verified against: Minecraft 26.2` to all Java files.
- **2-Space JSON Formatting**: Applied 2-space indentation to `fabric.mod.json` and `natural-reproduction.mixins.json`.
- **Platform Pages**: Added HTML CurseForge and Markdown Modrinth platform page docs.

## [1.0.2+26.2] - 2026-08-02

### Changed
- **GUI Migration**: Migrated optional client GUI from legacy ClothConfig to YACL (YetAnotherConfigLib v3) + ModMenu.

## [1.0.1+26.2] - 2026-08-02

### Added & Refined
- **Configurable Breeding Rate GameRule**: `natural-reproduction:rate` (default `24000` ticks).
- **Environmental Checks**: Habitat/food conditions (Grass/Wheat for Cows/Sheep, Mud/Crops for Pigs, Seeds/Hay for Chickens).
- **Brigadier Command Suite**: `/naturalreproduction` (`help`, `status`, `get`, `set`, `reset`, `reload`).
- **ModVersionGuard**: Knot ClassLoader safe guard check.
- **Automated Tests**: Unit testing suite `NaturalReproductionTest.java`.

## [1.0.0+26.2] - 2026-08-02

### Added
- **Initial Release**: Autonomous wild breeding, livestock genetics (`DasikAnimalGeneticsAPI`), size scaling, and breeding inheritance.

---

## 📜 Resolved Backlog Archive

### `[BL-NR-020]` Fix `DasikSupportHelper.openKofi(Screen)` ABI Mismatch Across `26.x` Anchors (`YaclScreenHelper`)
- **Resolved**: 2026-11-26
- **Category**: `[BUGFIX]` | **Priority**: `[CRITICAL]`
- **Target Scope**: `Active 26.x Anchors (26.1 -> 1.4.49+26.1, 26.2 -> 1.4.49+26.2, 26.3 -> 1.4.49+26.3) + Root Mirror`
- **Summary**: Replaced obsolete `DasikSupportHelper.openKofi(Screen)` calls in `YaclScreenHelper.java` with `ClientSupportScreenHelper.openKofi(screen)`, aligned `dasik-library` dependency bounds (`>=1.11.2` / `1.13.2`), added `testYaclScreenHelperKofiAbiParity()` bytecode constant-pool guard, and deployed `1.4.49+26.1/26.2/26.3` JARs across all archives and Modrinth profiles.

### `[BL-NR-015]` Gestation Timer Acceleration Bug, Beehive Despawn, Untamed Mate Stalling & YACL Screen Reflection Fix
- **Resolved**: 2026-11-25
- **Category**: `[BUGFIX]` | **Priority**: `[CRITICAL]`
- **Target Scope**: `All Anchors (1.20.1, 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3)`
- **Summary**: Resolve four interlinked biological reproduction, AI goal, and GUI reflection bugs across all 6 version anchors of `Natural Reproduction`:

### `[BL-NR-010]` Storefront Reconciliation: Align Mod Pages with Current Public Release
- **Resolved**: 2026-11-25
- **Category**: `[GOVERNANCE]` | **Priority**: `[HIGH]`
- **Target Scope**: `Platform Documentation & Metadata`
- **Summary**: Reconcile Modrinth and CurseForge storefront descriptions to reflect 100% ground-truth features of the current public release (Modrinth `1.4.37+1.21.11` / CurseForge `1.4.32+26.3`), strictly purging unreleased, in-development, or early-access mechanics.

### `[BL-NR-011]` Standalone Naturalist Compatibility Datapack & Player Support Package
- **Resolved**: 2026-11-25
- **Category**: `[REFINEMENT]` | **Priority**: `[HIGH]`
- **Target Scope**: `Datapack & Player Support (MC 1.20.1 & 1.21.1+)`
- **Summary**: Create a ready-to-drop universal vanilla datapack (`Doc/Players/Datapacks/Natural-Reproduction-Naturalist-Control.zip`) and player support guide that immediately lets players toggle off autonomous reproduction for any of the 47 **Naturalist** (`naturalist:*`) creatures on current public releases without waiting for a mod binary update, while remaining forward-compatible with upcoming native entity tags.
