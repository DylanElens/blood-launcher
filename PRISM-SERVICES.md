# How Prism Launcher works

Source snapshot [Prism Launcher at 40dc36e](https://github.com/PrismLauncher/PrismLauncher/tree/40dc36e340238f6966c5f343d2ecd05712079fbc). Paths below start in `launcher/` unless marked repo root. These are in-process responsibilities. Prism has a desktop entry point and local instance forwarding, with no general service API for external frontends.

## The mental model

Prism is a desktop application that prepares and starts Minecraft Java Edition. Its C++ and Qt modules share memory and coordinate work through tasks and signals. Microsoft, Mojang and mod catalogs are remote services. Minecraft runs in a separate Java process. A subsystem here means a group of responsibilities, regardless of how many classes implement it.

Imagine two instances, Vanilla and All the Mods. Each has a separate game directory for worlds, options, mods and configuration. They can reuse identical downloaded assets, libraries and Java runtimes. Picking one instance determines which files and settings the game sees.

- **Instance** — the saved choice of game version, loader, mods and settings, plus the game directory.
- **Launch profile** — the resolved main class, libraries, arguments and requirements for that combination of components. A profile describes what should run.
- **Launch session** — the temporary account context used for this run. Keep secrets out of the saved instance.
- **Game process** — the running JVM. The launcher watches its output and exit status. Minecraft and the selected mod loader handle gameplay and loading mods.

## Subsystems by responsibility

These are logical boundaries for understanding the source. They need no separate servers.

| Area | Responsibilities | Prism source landmarks |
|---|---|---|
| Desktop shell | Setup, library, editors, settings, progress, prompts and shortcuts | `ui/`, `Application.cpp`, `DesktopServices.cpp` |
| Storage and preferences | Data roots, defaults, per-instance overrides, migration and file operations | `settings/`, `BaseInstance.cpp`, `DataMigrationTask.cpp`, `FileSystem.cpp` |
| Instance lifecycle | Discover, group, create, copy, import, export and remove installations | `InstanceList.cpp`, `InstanceCopyTask.cpp`, `InstanceImportTask.cpp`, `archive/` |
| Identity | Sign in, refresh, verify ownership, choose a profile, manage skins | `minecraft/auth/`, `minecraft/skins/` |
| Metadata and resolution | Combine Minecraft and loader versions, evaluate OS rules, select dependencies and launch arguments | `meta/`, `minecraft/PackProfile.cpp`, `minecraft/Rule.cpp`, `minecraft/LaunchProfile.cpp` |
| Background work | Sequence jobs, report progress, handle errors and cancellation | `tasks/`, `launch/LaunchTask.cpp` |
| Network and cache | HTTP requests, proxies, concurrent transfers, validation and reuse | `net/` |
| Game installation | Prepare folders, client and libraries, asset index and objects, platform-native files | `minecraft/update/`, `minecraft/launch/ExtractNatives.cpp` |
| Java runtimes | Detect compatible runtimes, download when needed, verify version and memory settings | `java/`, `minecraft/launch/`, repository `libraries/javacheck/` |
| Pack providers | Search catalogs, interpret pack manifests, import overrides, fetch files and check updates | `modplatform/`, `InstanceImportTask.cpp` |
| Local content | Inspect and enable mods, manage resources, shaders, data packs and texture packs | `minecraft/mod/`, `ui/pages/instance/` |
| Worlds and multiplayer | Manage saves, read world metadata, list and ping servers, select a join target | `minecraft/WorldTasks.cpp`, `ui/pages/instance/ServersPage.cpp`, `minecraft/launch/MinecraftTarget.cpp` |
| Launch orchestration | Coordinate account, prerequisites, hooks, argument assembly, native extraction and startup | `LaunchController.cpp`, `minecraft/MinecraftInstance.cpp`, `launch/steps/` |
| Process supervision | Start Java, capture output, stop the game, interpret exit and run cleanup | `LoggedProcess.cpp`, `minecraft/launch/LauncherPartLaunch.cpp` |
| Diagnostics and media | Filter logs, inspect failures, manage screenshots and attach profilers | `console/`, `logs/`, `screenshots/`, `tools/` |
| Launcher maintenance | Launcher updates, news, localization, themes and icons | `updater/`, `news/`, `translations/`, `icons/`, `ui/` |

## Implementation details

| Responsibility | Source and behavior |
|---|---|
| Bootstrap and settings | `Application.cpp` — `Application::Application` sets the working directory to the data root, loads `INISettingsObject` using `BuildConfig.LAUNCHER_CONFIGFILE`, registers defaults and constructs shared models, networking and caches. Resolve paths from settings, including additional instance directories. |
| Instance catalog | `InstanceList.cpp` — `discoverInstances`, `loadInstance`, `loadGroupList` map instance IDs to roots, read each `instance.cfg` and global `instgroups.json`. Default root is `instances/`. `minecraft/MinecraftInstance.cpp` — `gameRoot()` prefers `minecraft/` and accepts an existing `.minecraft/` when the former is absent. |
| Component resolution | `minecraft/PackProfile.cpp` — `load` and `save_internal` persist `mmc-pack.json`. `minecraft/ComponentUpdateTask.cpp` resolves components for the launch profile. `meta/BaseEntity.cpp` fetches through the shared cache under `meta/`. Default metadata base is `https://meta.prismlauncher.org/v1/` (repo root `CMakeLists.txt`, `Launcher_META_URL`). |
| Accounts | `minecraft/auth/AuthFlow.cpp` — `AuthFlow` sequences Microsoft OAuth browser/device login or refresh, Xbox user authentication, XSTS, Minecraft Services launcher login, entitlements, profile and skin. `Application.cpp` binds `AccountList` to `accounts.json`. `minecraft/auth/AccountData.cpp` — `tokenToJSONV3` writes tokens including refresh tokens. Keep this file and `AuthSession` private to the backend. |
| Downloads | `net/NetJob.h` — `NetJob` groups concurrent work. `net/Request.cpp` uses Qt networking, proxy configuration from `Application::updateProxySettings`, timeouts and user agent. `net/HttpMetaCache.cpp` tracks entries in the `metacache` index file separately from payloads in `libraries/`, `assets/indexes/`, `cache/` and other registered bases. Mojang defaults include `libraries.minecraft.net` and `resources.download.minecraft.net`. |
| Java | `minecraft/launch/AutoInstallJava.cpp` — `executeTask` considers compatible Java majors, overrides, pinned paths and automatic download settings. See `java/JavaInstallList.cpp`, `java/JavaChecker.cpp`, `java/download/`. Managed runtimes default to `java/`, downloads use `cache/java/`. |
| Mods and packs | `modplatform/ResourceAPI.h` — `searchProjects`, `getProject`, version and dependency queries. Adapters in `modplatform/modrinth/ModrinthAPI.cpp` (Modrinth v2) and `modplatform/flame/FlameAPI.cpp` (CurseForge v1). `InstanceImportTask.cpp` — `processZipPack` handles archive import. Other integrations include FTB, ATLauncher, Technic and packwiz under `modplatform/`. |

Endpoint constants live in repo root `buildconfig/BuildConfig.h`. Keep credentials behind `Application::getMSAClientID`, `getFlameAPIKey` and `getModrinthAPIToken`.

## Launch path

1. `Application::launch` creates a `LaunchController`. In `LaunchController.cpp`, `decideAccount`, `decideLaunchMode`, `login` and `launchInstance` handle selection, refresh, offline/demo decisions and session setup. Several branches open modal dialogs.
2. `MinecraftInstance::createLaunchTask` orders folder setup, optional server lookup and pre-load command, `MinecraftLoadAndCheck`, Java selection and verification. Online launches claim the account and run `createUpdateTask` for folders, libraries, legacy FML and assets. Offline launches use `EnsureOfflineLibraries`.
3. Jar preparation, mod scanning, memory checks, optional pre-launch command, native extraction and asset reconstruction precede `minecraft/launch/LauncherPartLaunch.cpp`. Its `executeTask` writes the launch script to the Java helper process. Optional post-exit commands follow gameplay.
4. `launch/LaunchTask.cpp` sequences steps and can wait for progress handling or launch approval. Preserve `readyForLaunch`, `proceed()`, cancellation and `censorPrivateInfo` when replacing the controller UI.

## What Blood Launcher will build independently

Prism starts a Java helper named `org.prismlauncher.EntryPoint` and sends it a launch script. For a first modern vanilla version we can start Java directly using the main class and arguments supplied in Mojang’s version metadata. No Prism executable, helper JAR, metadata service, configuration or account store is required.

1. **Create an instance.** Save a name, game directory and exact version ID under our own data root.
2. **Resolve the version.** Look up the ID in [Mojang’s version manifest](https://piston-meta.mojang.com/mc/game/version_manifest_v2.json). Read the version JSON, apply platform and feature rules, and produce a list of required artifacts, Java requirements, main class and argument templates.
3. **Prepare files.** Match a local Java runtime, fetch missing client and library JARs, asset index, asset objects and required logging files. Verify published hashes, reuse valid files and extract natives when required.
4. **Authorize play.** Use our own registered client and supported Microsoft, Xbox and Minecraft services to establish an entitled profile. Keep refresh credentials in OS secret storage. Development can use fake sessions for planning tests only.
5. **Run and supervise.** Fill argument templates at launch time. Supply the classpath, game directory, assets and session to Java as individual arguments. Capture redacted output, handle cancellation and publish the exit result.

A useful early test is resolving one pinned version using saved metadata fixtures and asserting the expected file list and argument templates without credentials or network access. The first end-to-end test is reaching the vanilla title screen on a clean machine with an authorized account. A repeat launch should reuse valid downloads.

For a pack like All the Mods, add a pack importer and loader installer. The importer interprets the manifest, retrieves permitted files and applies overrides. The loader installer adds version-specific libraries, processors and launch requirements. The same download, Java and supervision modules can then serve both vanilla and modded instances.
