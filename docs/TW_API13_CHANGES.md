# NecroLens Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/Jukkales/NecroLens> (remote `upstream`, default branch `main`). Fork: <https://github.com/EnderWolf50/NecroLens> (remote `origin`, default branch `api13`).
- Base: `ef67c90abdb21bf47f7e59a7eef2140ecfafdfe2` ("Merge pull request #27 from DerLederPeter/main", 2025-12-22; `git describe --tags` gives `v1.0.8.10-8-gef67c90`). Although merged on 2025-12-22, the merged PR commits were authored in November 2025 (PR #28 Pilgrim's Traverse mob data on 2025-11-25 and PR #27 German typo fix on 2025-11-19). At this commit `NecroLens/NecroLens.csproj` uses `Dalamud.NET.Sdk/13.0.0`, `net9.0-windows7.0`, `ECommons` `3.0.1.3`, `Version` `0.0.0.0`, lockfile restore, and `NecroLens/NecroLens.json` declares `"DalamudApiLevel": 13`.
- Evidence: the next upstream commit moving off API 13 is `e3f40bf7a4046a89f43d23d17a92a40fd10c280d` ("Merge pull request #31 from Jemdo/api14-with-74-changes", 2025-12-22), whose first parent is the base. It upgrades `Dalamud.NET.Sdk` from `13.0.0` to `14.0.1`, `TargetFramework` from `net9.0-windows7.0` to `net10.0-windows7.0`, `ECommons` from `3.0.1.3` to `3.1.0.6`, and removes `"DalamudApiLevel": 13` from `NecroLens/NecroLens.json`.
- Submodules: none.
- Other remotes compared: `reference` (<https://github.com/cycleapple/NecroLens>, branch `api13-tw`, merged at `d664647855a9a537e82df02f6c7f020fe9440994`, tip `aad2e7b0fea11e5783adc0ede37fd004296a6149`, `Version` `1.0.8.13`). None of its changes were ported: its `BaseId` -> `DataId` workaround (`98cd7c2`) is unnecessary on Taiwan Dalamud `13.0.0.16` where `IGameObject.BaseId` exists and `DataId` is obsolete; its remaining changes are Traditional Chinese UI translations (`50fcf9e`, `aad2e7b`) and version/repository metadata bumps.

## Changes

- `NecroLens/util/DeepDungeonUtil.cs`: in `TryFindPomanderByName`, fall back to `e.Name.ToString()` when `e.Singular.ToString()` is empty. Verified against Taiwan 7.3 `sqpack` (`DeepDungeonItem`, 39 rows): all 38 non-zero rows have an empty `Singular` cell while rows 1-35 populate `Name` (e.g. row 1 `魔陶器：咒印解除`, row 20 `魔科學器：緩速`). Without this fallback, `/pomander <name>` can never match localized pomander names via the sheet on the Taiwan client. Clients whose `Singular` column is populated keep upstream behavior unchanged.
- Taiwan Traditional Chinese interface: added `NecroLens/Data/Strings.zh-TW.resx` (all 85 neutral keys translated, so no key falls back to the Simplified Chinese `zh` resource through the `zh-TW` → `zh-Hant` → `zh` parent chain), the catalog `NecroLens/Localization/zh-TW.json` (embedded) with `NecroLens/Loc.cs` for the non-resx literals (`/pomander` help, pomander chat messages, the localization button and the debug tab's data-collection text), and the inventory `docs/zh-TW-inventory.tsv`. With the language setting on its default (client language), Dalamud's `tw` now selects `zh-TW` in `NecroLens/NecroLens.cs` and `NecroLens/Windows/ConfigWindow.cs`; the startup culture is now set right after the configuration loads, before the windows and commands are created, so the configuration window title and command help also use it. Hardcoded: the manifest `Punchline` and `Description` in `NecroLens/NecroLens.json` are written in Chinese.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory. The commands pass it explicitly as `DalamudLibPath`.

Build command, run from the repository root:

```bash
dotnet restore NecroLens/NecroLens.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build NecroLens/NecroLens.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

Last verified build: 2026-11-27, commit `ead7f2ace` (the subsequent docs commit adds only `AGENTS.md` and `docs/TW_API13_CHANGES.md`; the plugin source is identical to `ead7f2ace`):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: `0.0.0.0` (upstream `NecroLens/NecroLens.csproj` leaves `<Version>0.0.0.0</Version>` and injects `-p:AssemblyVersion=<tag>` in CI).
- Package: `NecroLens/bin/Release/NecroLens/latest.zip`.
- `latest.zip` SHA-256: `0dc44e560b1a8c70fba757abc23caf16971ccc7c239ac52e47a7d79c24e528ac`.

Mechanical checks completed against Taiwan 7.3 game data and Dalamud `13.0.0.16`:

- Signature scan: 2 of 2 distinct signatures in `NecroLens/Service/DeepDungeonService.cs` (`ActorControlSig` line 35, `SystemLogSig` line 40) match the Taiwan `ffxiv_dx11.exe` once each.
- Runtime enum & sheet probe: `ClientLanguage.TraditionalChinese` (`7`) maps via `ToLumina()` to `Lumina.Data.Language.TraditionalChinese` (`8`), loading `DeepDungeonItem` cleanly; all 9 hooked `SystemLogMessage` IDs match the expected Taiwan Deep Dungeon log messages.
- Ad-hoc focused verification (RED -> GREEN): confirmed `DeepDungeonItem` lookup for `咒印解除`, `緩速`, and `強化` returned no matches before the fix and returned `[1]`, `[20]`, and `[3, 4]` after adding the `Name` fallback.

## Runtime verification

Confirmed in game: none.

Pending in the Taiwan client:

- Load and reload NecroLens and verify both `ActorControlSelf` and `SystemLogMessage` hooks attach cleanly.
- Enter a Deep Dungeon (PotD, HoH, or EO) and verify automatic floor entry detection, floor transfer updates, ESP overlay rendering (enemies, aggro cones/circles, chests, traps, passage/return), and `/necrolens` + `/necrolenscfg` windows.
- Verify `DeepDungeonMap` addon node lookups in `NecroLens/Model/FloorDetails.cs` (node 26 floor-number text parsing via `\d+` and node 16 passage progress image `PartId * 10`).
- Verify pomander tracking (including double-chest pomander name display from `DeepDungeonService.PomanderNames`) and `/pomander <name>` with Traditional Chinese names (e.g. `/pomander 咒印解除`), including `DeepDungeonStatus` callback 11 execution.
- Verify chest auto-interact and `/openchest`.
- With Dalamud's language set to `tw` and NecroLens's language on the default, verify the configuration window (title, tabs, ESP settings, chest options, debug tab), the main window (traps, passage, floor effects, floor and respawns), trap and chest labels in the overlay, `/necrolens`, `/necrolenscfg`, `/openchest` and `/pomander` help, and the `/pomander` chat messages are Traditional Chinese, not Simplified. Switch Dalamud to English, reload the plugin, and verify they return to English.

## Rebase policy

Do not fast-forward `api13` across the API 14 transition `e3f40bf7a4046a89f43d23d17a92a40fd10c280d`; the base `ef67c90abdb21bf47f7e59a7eef2140ecfafdfe2` is its first parent, so no newer upstream revision stays on API 13. Review and cherry-pick later upstream fixes (such as mob data updates) individually only after verifying API 13 and game 7.3 compatibility. Keep the base above when rebuilding or distributing this branch.
