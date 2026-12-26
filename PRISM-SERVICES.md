# Prism Launcher services for a native frontend

Source snapshot [Prism Launcher at 40dc36e](https://github.com/PrismLauncher/PrismLauncher/tree/40dc36e340238f6966c5f343d2ecd05712079fbc). Paths below start in `launcher/` unless marked repo root. These are in-process responsibilities. Prism has a desktop entry point and local instance forwarding, with no general service API for external frontends.

## Service map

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

## Frontend integration order

- **First launch.** Use `prismlauncher --launch <instance-id>` for a prototype. `Application.cpp` parses the flag and can forward it via `LocalPeer` to an existing process. Process exit alone cannot establish game completion. Prism may still show dialogs.
- **Read models.** For native controls, add a small local bridge in the Qt process. Snapshot `InstanceList`, `AccountList` and `Meta::Index` on their owning thread. Return stable IDs and display fields, keeping Qt model indexes and credentials internal. Let Prism own writes, including delayed `PackProfile` saves.
- **Jobs and prompts.** Map `tasks/Task.h` signals to job IDs, status, progress and terminal outcomes. Expose cancellation only when supported. Replace dialog calls with explicit prompt/reply events before attempting unattended launch or import. Stream censored logs and distinguish game exit from task failure.
- **Dependencies.** Repo root `CMakeLists.txt` specifies C++23, Qt 6.8+ (including Widgets, Network and NetworkAuth), ECM, cmark, LibArchive, toml++ and zlib. Preserve `libraries/javacheck` and `libraries/launcher` Java helpers. A standalone core would also need injected settings, paths, network and cache access in place of `APPLICATION` globals, plus a Qt event loop for asynchronous work.
