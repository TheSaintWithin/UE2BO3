# CoDExport — Unreal Engine to Black Ops III Asset Exporter

![Version](https://img.shields.io/badge/version-0.4.2-blue) ![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.5-black) ![Status](https://img.shields.io/badge/status-active%20development-orange)

CoDExport is an all-in-one Unreal Engine 5 editor plugin designed to streamline asset porting into **Call of Duty: Black Ops III Mod Tools**. Export geometry, textures and GDT definitions directly from Unreal Engine, without requiring Maya for native XMODEL_BIN conversion.

## Tools

All three tools are accessible through the dedicated CoDExport toolbar or top-level menu.

| Tool | Purpose |
| --- | --- |
| Decal Exporter | Convert decals into textured static mesh assets. |
| Static Mesh Exporter | Export models, materials, textures and optional LODs. |
| Texture Porter | Generate BO3 brush materials from Unreal materials and texture sets. |

## Decal Exporter

- Single and batch decal conversion into flat textured static meshes.
- Native XMODEL_BIN export; optional FBX and OBJ/MTL for external editing.
- Automatic UV generation and PNG material baking.
- Transparency retained in the base colour alpha channel, without separate opacity or transparency files.
- Estimated height-map generation and fallback normal-map generation.
- Automatic exclusion of 1×1 textures.
- Automatic XModel, material and named image GDT definitions, with one shared GDT per batch.
- Custom GDT and package folder names.
- Zero position and rotation while preserving original decal dimensions.
- BO3-compatible `lit_transparent` materials and static decal sorting.

Available categories: water, oil, blood, foliage, cracks, dirt, mud, rust, damage, grime, paint, graffiti, stains, debris, snow and other. The selected category is included in generated asset names.

## Static Mesh Exporter

- Single and batch exports from the World Outliner or Content Browser.
- Native XMODEL_BIN version 7 generation.
- Original triangulated render geometry, UV0, vertex normals and vertex colours.
- Multiple material slots and actor material overrides.
- Original mesh pivot preservation and centimetre-to-inch conversion.
- Automatic material baking, PNG generation and GDT registration.
- Opaque and transparent material detection.
- Custom asset prefixes and suffixes.
- Automatic surface prediction with concrete as the fallback.
- Surface-dependent custom gloss settings, with conservative non-liquid maximum values of 4–6.
- Organised BO3 export packages.

### Optional LOD Export

Export up to eight available render LODs per model. Only existing LODs are exported, sharing their material and texture assets. The GDT automatically assigns the corresponding files:

| Unreal LOD | BO3 GDT property |
| --- | --- |
| LOD0 | `filename` |
| LOD1 | `mediumLod` |
| LOD2 | `lowLod` |
| LOD3 | `lowestLod` |
| LOD4 | `lod4File` |
| LOD5 | `lod5File` |
| LOD6 | `lod6File` |
| LOD7 | `lod7File` |

### Surface Prediction

Model and material names are analysed to predict surface types such as wood, metal, glass, water, foliage, dirt and sand. Unknown surfaces default to concrete. Gloss values are adjusted according to the predicted surface to avoid excessively glossy ordinary props.

## Texture Porter

Convert selected Unreal materials or matching texture sets into BO3-compatible brush materials for Radiant.

- Single and batch exporting from the Content Browser.
- Automatic matching of related texture maps by filename and source directory.
- Selectable texture resolution and surface type.
- Custom material prefixes and surface-dependent gloss settings.
- PNG conversion and automatic material/image GDT generation.
- Alpha preservation and exclusion of unnecessary 1×1 textures.
- Unique material and image names and drag-and-drop packaging.

### Supported Resolutions

128 × 128, 256 × 256, 512 × 512, 1024 × 1024, 2048 × 2048 and 4096 × 4096.

### Texture Recognition

| Texture type | Naming examples |
| --- | --- |
| Base colour | `_basecolor`, `_albedo`, `_diffuse`, `_d` |
| Normal | `_normal`, `_normalmap`, `_n` |
| Roughness | `_roughness`, `_r` |
| Metallic | `_metallic`, `_m` |
| Specular | `_specular` |
| Height | `_height` |
| Ambient occlusion | `_ao` |
| Packed maps | `_orm` |
| Opacity | `_opacity` |
| Transparency | `_transparency` |

Colour and normal maps are automatically registered and assigned in the GDT. Additional available maps are exported for manual material editing. Opacity and transparency inputs are combined into the colour alpha channel rather than exported separately.

## Automatic Asset Naming

CoDExport generates short, lowercase names for models, materials, image assets, texture files and LOD files. Custom prefixes and suffixes are available where applicable. Unique identifiers and collision checks reduce naming conflicts within batches and between exports.

Examples:

```text
decal_water_a1b2c3d4e5f6
decal_blood_e7f8a9b0c1d2
dz_x_a1b2c3d4e5f6_prop
dz_concrete_01_a12b34c56d
dz_wood_02_e78f90a12b
```

## Automatic GDT Generation

Depending on the selected exporter, generated GDTs include XModel, material and image assets, LOD assignments, surface and material types, custom gloss, image semantics, compression, transparency settings and model/texture paths. Materials reference named image assets rather than raw PNG paths. Each batch uses a shared GDT.

## Export Package Structure

Model and decal exports use dedicated package directories:

```text
model_export/
└── custom_package/
    ├── textures/
    │   ├── asset_c.png
    │   ├── asset_n.png
    │   └── asset_height.png
    ├── models/
    │   ├── asset.xmodel_bin
    │   ├── asset_lod1.xmodel_bin
    │   └── asset_lod2.xmodel_bin
    └── gdt/
        └── asset_pack.gdt
```

Static mesh packages also provide a GDT copy in `source_data` for APE discovery. Register only one copy of the GDT.

Texture Porter packages use the conventional BO3 texture directory:

```text
texture_assets/
└── custom_texture_package/
    ├── asset_c.png
    └── asset_n.png
source_data/
└── texture_pack.gdt
```

Export contents vary by tool and available asset data. Copy the relevant package folders into the BO3 installation and verify assets in APE before use in Radiant.

## Installation

### Requirements

- Unreal Engine 5.5 (untested on other versions)
- Visual Studio C++ build tools compatible with UE5.5
- Call of Duty: Black Ops III Mod Tools

### Instructions

1. Download the latest CoDExport release ZIP.
2. Extract the archive into your Unreal project’s `Plugins` directory.
3. Launch your project and allow Unreal Engine to compile the plugin if prompted.
4. Enable CoDExport in the Plugins menu if necessary.
5. Access the tools from the CoDExport toolbar or top-level menu.

```text
YourProject/
├── Content/
├── Config/
├── Plugins/
│   └── CoDExport/
│       ├── CoDExport.uplugin
│       ├── Source/
│       └── Resources/
└── YourProject.uproject
```

When upgrading, close Unreal Engine and remove the previous plugin folder before installing the new release. Do not install CoDExport alongside the original DecalMeshExporter plugin. Update any old plugin references in your `.uproject` file if needed.

## Why Use CoDExport?

Traditional asset porting often involves multiple applications, repetitive texture conversion, manual material configuration and GDT creation. CoDExport brings these steps into a unified Unreal Engine workflow, reducing repetitive work and improving asset organisation so map creators can spend more time building maps.

## v0.4.2 Release Changelog

- Added main toolbar integration and a dedicated top-level menu.
- Introduced the Texture Porter with selectable resolutions and texture set recognition.
- Added configurable texture material prefixes.
- Added optional static mesh exporting with up to eight LODs.
- Added surface-type prediction and concrete fallback.
- Improved custom gloss settings and asset organisation.
- Retained the existing decal export workflow and UE5.5 dependency fixes.

## Known Limitations

CoDExport is under active development.

- Complex, procedural and scene-dependent Unreal shaders may require manual adjustment in BO3.
- Generated height maps are approximations of surface depth.
- Decals are converted into flat cards rather than conforming to surrounding geometry.
- Nanite meshes may export fallback render geometry.
- Skeletal meshes, animations, instanced static meshes and dedicated collision mesh exporting are not currently supported.
- Static mesh exporting currently uses UV channel 0.
- Additional material maps may require manual assignment in APE.
- Texture Porter direct texture conversion currently supports BGRA8 and G8 source formats.
- Surface prediction is name-based and may require correction.
- Unique identifiers cannot be checked against an unseen APE database.
- Compatibility outside UE5.5 is not guaranteed.
- New v0.4.2 functionality requires further compilation and runtime testing in Unreal Engine and BO3 Mod Tools.

Please report bugs, compilation errors or incorrectly exported assets through the repository's GitHub Issues page.

## Disclaimer

CoDExport is an unofficial community-developed tool and is not affiliated with Epic Games, Activision or Treyarch. Users are responsible for ensuring they have permission to export, modify and redistribute assets processed with this plugin.

---

**CoDExport — From Unreal Engine to Black Ops III, with fewer steps.**
