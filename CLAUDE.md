# CLAUDE.md

DrsXrTestContent is a content-only UE 5.8 plugin holding DrsXrFramework's test and showroom maps and their assets. Host projects include it as a submodule at `Plugins/DrsXrTestContent`; it is developed in DrsXrTestProject.

## Rules

- **Licences:** third-party assets are CC0 by preference, CC-BY only with a credit. Every third-party asset gets a row in [`Licences.md`](Licences.md) and source, author and licence metadata tags on the asset. Nothing whose licence forbids redistributing the asset itself, because this repository is public.
- **Source files are never committed.** They live in a `DrsAssets` folder next to the host project (or where `DRS_ASSETS` points). `.gitignore` excludes the common source formats.
- **Engine content is referenced, never copied.**
- **Asset names** use Epic's recommended prefixes (`SM_`, `M_`, `MI_`, `T_` and so on).
- **Layout:**
  - `Materials/` holds the masters, and one folder per shared material, named for the surface (`Materials/WoodFineBrown/` holds `MI_WoodFineBrown` and its `T_WoodFineBrown_D`, `_N` and `_ARM`). A shared material tiles, so any prop can use it.
  - `Props/<Group>/<Object>/` holds the object's mesh, plus any material and textures made for that object's own UVs, named for the object (`Props/Tables/WoodenTable/` holds `MI_WoodenTable`). The groups are `Plants`, `Tables`, `Environment` (the room shell and its fittings, such as skirting and doors) and `Decor` (wall art and ornaments). `Decor/Artwork/` holds the images hung in frames and on panels, each as `MI_<Image>` and `T_<Image>_D`. A new kind of prop needs a new group, so ask first.
  - `Skies/<Sky>/` holds a sky's cube texture and its instance of the unlit `M_Sky` master (`Skies/CountrysideDay/` holds `T_CountrysideDay_Cube` and `MI_CountrysideDay`).
  - Material slots name the object's parts (`Top`, `Frame`), not materials.
- **Tiling:** generated meshes have 1 UV unit per metre. `M_Prop`'s `TileSize` parameter is the real-world size of one texture tile in metres, set on each shared instance from the size its source publishes. Object-bound instances leave it at 1.
- **Tint:** `M_Prop`'s `Tint` multiplies the base colour and defaults to white, which changes nothing. Set it on an instance to darken or shift a material.
- **Masters:** `M_Prop` for opaque, one-sided surfaces; `M_Foliage`, its masked, two-sided copy with an `Opacity` texture and alpha to coverage (so MSAA smooths the cut-out edges), for leaves and other cut-out cards; `M_CarpetTile` for floors laid in tiles, each turned and shaded a little differently; `M_Sky` for skies. A new kind of surface needs a new master, so ask first.
- **Quest 3 and later standalone:** 1-2K textures, LODs on meshes of 2,000 triangles or more, no Nanite, mostly baked lighting, shared master materials with instances.
- **New maps:** start a test or showroom map from File > New Level > Showroom (Office) or Showroom (Countryside), which the host's `DefaultEngine.ini` lists (after an editor restart). Each copy swaps the table layout and adjusts PlayerStart. The Office template's projector screen has a `Screen` socket on its viewing area's centre, facing the room, for a widget component showing the test's information.
- **Dependencies:** the `.uplugin` lists only plugins its assets need. Editing tools are enabled by the host project. DrsXrFramework must never depend on this plugin.
