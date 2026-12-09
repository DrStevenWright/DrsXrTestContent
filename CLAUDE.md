# CLAUDE.md

DrsXrTestContent is a content-only UE 5.8 plugin holding DrsXrFramework's test and showroom maps and their assets. Host projects include it as a submodule at `Plugins/DrsXrTestContent`; it is developed in DrsXrTestProject.

## Rules

- **Licences:** third-party assets are CC0 by preference, CC-BY only with a credit. Every third-party asset gets a row in [`Licences.md`](Licences.md) and source, author and licence metadata tags on the asset. Nothing whose licence forbids redistributing the asset itself, because this repository is public.
- **Source files are never committed.** They live in a `DrsAssets` folder next to the host project (or where `DRS_ASSETS` points). `.gitignore` excludes the common source formats.
- **Engine content is referenced, never copied.**
- **Asset names** use Epic's recommended prefixes (`SM_`, `M_`, `MI_`, `T_` and so on).
- **Quest 3 and later standalone:** 1-2K textures, LODs on meshes of 2,000 triangles or more, no Nanite, mostly baked lighting, shared master materials with instances.
- **Dependencies:** the `.uplugin` lists only plugins its assets need. Editing tools are enabled by the host project. DrsXrFramework must never depend on this plugin.
