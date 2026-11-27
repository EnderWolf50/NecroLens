# NecroLens Taiwan API 13 branch

`api13` keeps Jukkales/NecroLens at its last Dalamud API 13 revision for the Taiwan client (game 7.3), plus the changes in `docs/TW_API13_CHANGES.md`. Read that record before changing this branch.

## Invariants

- Keep `NecroLens/NecroLens.csproj` `<Version>0.0.0.0</Version>` matching upstream (upstream CI injects `-p:AssemblyVersion=<tag>` at build time).
- Keep `IGameObject.BaseId` rather than reverting to obsolete `IGameObject.DataId`; `BaseId` is present in the Taiwan Dalamud API 13 runtime (`13.0.0.16`).
- Keep the `DeepDungeonItem.Name` fallback when `Singular` is empty in `NecroLens/util/DeepDungeonUtil.cs`, because Taiwan 7.3 `DeepDungeonItem` rows populate `Name` and leave `Singular` blank.
