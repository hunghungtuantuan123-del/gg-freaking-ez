# DonutUtil / 225 Client (Fabric 1.21.10)

## Phim tat mac dinh
- Mo ClickGUI: `Right Shift`
- `AnchorMacro` (COMBAT): `R`
- `AutoDoubleHand` (COMBAT): `V`
- `AuctionSniper` (DONUT): `L`
- `SpawnerProtect` (DONUT): `K`
- `StashFinder` (DONUT): `J`
- `AutoLog` (MISC): `O`

## Build tu dong bang GitHub Actions
1. Cap nhat dung `yarn_mappings`, `loader_version`, `fabric_version` cho 1.21.10 trong `gradle.properties` (lay tu https://fabricmc.net/develop/).
2. Upload toan bo noi dung thu muc nay (bao gom ca `.github/workflows/build.yml`) len 1 repo GitHub.
3. Vao tab **Actions** -> cho workflow **Build DonutUtil Fabric Mod** chay xong -> tai file `.jar` trong muc **Artifacts** (`donut-util-1.21.10-jar`).
