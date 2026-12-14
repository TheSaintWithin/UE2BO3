CoDExport — Unreal Engine to Black Ops III Asset Exporter

Version: v0.4.2
Supported Engine: Unreal Engine 5.5
Target Game: Call of Duty: Black Ops III – Mod Tools

Overview

CoDExport is an all-in-one Unreal Engine 5 editor plugin designed to streamline the process of porting assets directly into Black Ops III Mod Tools.

The plugin eliminates many of the manual steps traditionally required when exporting assets through Maya, converting textures, creating materials and configuring GDT files in Asset Property Editor (APE).

CoDExport provides three dedicated tools accessible through a unified toolbar within Unreal Engine:

Decal Exporter

Static Mesh Exporter

Texture Porter

All three tools support automated asset naming, texture processing, GDT generation and organised export packages designed for Black Ops III.

Decal Exporter

Convert Unreal Engine decals into textured static meshes ready for use in Black Ops III Radiant.

Features

Single and batch decal exporting.

Automatic conversion of decals into static mesh geometry.

Native XMODEL_BIN exporting without requiring Maya.

Optional FBX and OBJ/MTL exporting for external editing.

Automatic UV generation.

Material texture baking and PNG conversion.

Transparency preserved within the base colour alpha channel.

Automatic height-map generation.

Normal-map generation when a suitable normal map is unavailable.

Automatic exclusion of unnecessary 1×1 textures.

No separate opacity or transparency textures.

Automatic material, image and XModel GDT generation.

One shared GDT per export batch.

Custom GDT and package folder names.

Automatic resetting of exported model position and rotation to zero.

Original decal dimensions preserved.

Decal Categories

Organise exported decals using predefined categories, including:

Water

Oil

Blood

Foliage

Cracks

Dirt

Mud

Rust

Damage

Grime

Paint

Graffiti

Stains

Debris

Snow

Other

Each category is automatically incorporated into the generated asset names.

Material Configuration

Decal materials are automatically configured using BO3-compatible lit_transparent material settings, static decal sorting and named image asset references.

Static Mesh Exporter

Export static meshes directly from Unreal Engine into Black Ops III's native XMODEL_BIN format, bypassing the traditional Maya conversion workflow.

Features

Single and batch static mesh exporting.

Export directly from the World Outliner or Content Browser.

Native XMODEL_BIN version 7 generation.

Multiple material slot support.

Actor material override support.

Original mesh geometry and triangulation.

Vertex normals, vertex colours and UV coordinates.

Original mesh pivot preservation.

Automatic centimetre-to-inch unit conversion.

Automatic material baking.

PNG texture generation.

Automatic material and image asset registration.

Opaque and transparent material detection.

Custom asset prefixes and suffixes.

Automatic surface-type prediction.

Concrete fallback when a surface type cannot be identified.

Surface-dependent custom gloss settings.

Automatic XModel and material GDT generation.

Organised drag-and-drop export packages.

LOD Support

The Static Mesh Exporter supports exporting up to eight available levels of detail per model.

LOD exporting is optional and can be enabled before export. Only available LODs are exported, and all LODs share their corresponding material and texture assets.

The generated XModel GDT automatically assigns the appropriate LOD files.

LOD

GDT Property

LOD0

filename

LOD1

mediumLod

LOD2

lowLod

LOD3

lowestLod

LOD4

lod4File

LOD5

lod5File

LOD6

lod6File

LOD7

lod7File

Intelligent Surface Prediction

CoDExport analyses model and material names to predict suitable surface types, helping reduce the amount of manual configuration required in APE.

Surface types include concrete, wood, metal, glass, water, foliage, dirt, sand and more.

Custom gloss settings are automatically adjusted according to the predicted surface. Non-liquid surfaces use more conservative maximum gloss values between 4 and 6, preventing excessively glossy materials.

Texture Porter

The Texture Porter converts Unreal Engine textures and materials into BO3-compatible materials for use on brushes and surfaces within Radiant.

This tool is designed to simplify the process of importing large texture collections without manually creating individual image and material assets in APE.

Features

Single and batch material exporting.

Direct texture asset exporting.

Automatic matching of related texture maps.

User-selectable texture resolution.

User-selectable surface type.

Custom material prefixes.

Automatic surface-dependent gloss configuration.

Automatic PNG texture conversion.

Automatic material and image GDT generation.

Alpha-channel preservation.

Automatic exclusion of unnecessary textures.

Unique material and image naming.

Drag-and-drop BO3 export packages.

Supported Export Resolutions

128 × 128

256 × 256

512 × 512

1024 × 1024

2048 × 2048

4096 × 4096

Automatic Texture Recognition

The Texture Porter recognises common texture naming conventions and groups related images together.

Texture Type

Supported Naming Examples

Base Colour

_basecolor, _albedo, _diffuse, _d

Normal

_normal, _normalmap, _n

Roughness

_roughness, _r

Metallic

_metallic, _m

Specular

_specular

Height

_height

Ambient Occlusion

_ao

Packed Maps

_orm

Opacity

_opacity

Transparency

_transparency

Colour and normal maps are automatically registered and assigned within the generated GDT. Additional maps are exported where available for further material editing.

Opacity and transparency inputs are combined into the colour texture's alpha channel rather than exported as separate images.

Automatic Asset Naming

CoDExport automatically generates short, lowercase and unique asset names to reduce naming conflicts and avoid unnecessarily long asset names in APE.

The naming system applies to:

XModels

Materials

Image assets

Texture files

LOD files

Custom prefixes and suffixes provide additional control over asset organisation.

Example names:

decal_water_a1b2c3d4e5f6
decal_blood_e7f8a9b0c1d2
dz_x_a1b2c3d4e5f6_prop
dz_concrete_01_a12b34c56d
dz_wood_02_e78f90a12b

Collision checks and unique identifiers help prevent duplicate names within export batches and reduce conflicts between separate exports.

Automatic GDT Generation

CoDExport automatically generates GDT files containing the relevant asset definitions and references.

Depending on the selected exporter, this includes:

XModel assets.

Material assets.

Image assets.

LOD file assignments.

Surface types.

Material types.

Custom gloss settings.

Texture compression settings.

Image semantics.

Transparency settings.

Texture paths.

Model paths.

Image assets are registered individually and referenced by their asset names rather than linking material properties directly to raw PNG paths.

Each export batch is organised into a shared GDT, reducing unnecessary file clutter.

Export Package Structure

Model and decal exports are organised into dedicated package directories.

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

Texture Porter exports use a BO3-style texture directory:

texture_assets/
└── custom_texture_package/
    ├── asset_c.png
    └── asset_n.png

source_data/
└── texture_pack.gdt

Export contents vary depending on the selected tool and available asset data.

Installation

Requirements

Unreal Engine 5.5

Visual Studio C++ build tools compatible with UE5.5

Call of Duty: Black Ops III Mod Tools

Installation Instructions

Download the latest CoDExport release.

Extract the ZIP archive.

Copy the CoDExport folder into your Unreal Engine project's Plugins directory.

Launch your Unreal Engine project.

Allow Unreal Engine to compile the plugin when prompted.

Enable CoDExport through the Plugins menu if necessary.

Access the exporter through the CoDExport toolbar or top-level menu.

Your project directory should look like this:

YourProject/
├── Content/
├── Config/
├── Plugins/
│   └── CoDExport/
│       ├── CoDExport.uplugin
│       ├── Source/
│       └── Resources/
└── YourProject.uproject

When upgrading from an older version, remove the previous plugin folder before installing the new release. Do not install CoDExport alongside the original DecalMeshExporter plugin.

Why Use CoDExport?

Traditional asset porting can involve multiple applications, repetitive material configuration and manual GDT creation.

CoDExport combines these processes into a single Unreal Engine workflow.

No Maya installation required for native XMODEL_BIN exporting.

Less time spent manually creating GDT assets.

Reduced repetitive texture conversion.

Consistent naming across large asset collections.

Automated material configuration.

Faster batch asset porting.

Improved organisation of exported assets.

Fewer intermediate conversion steps.

The goal is to allow developers and map creators to spend more time building their maps and less time preparing assets.

v0.4.2 Release Changelog

Added main toolbar integration.

Added a dedicated CoDExport top-level menu.

Introduced the Texture Porter tool.

Added optional static mesh LOD exporting.

Added support for up to eight LODs per XModel.

Added automatic surface-type prediction.

Added concrete surface fallback.

Improved custom gloss settings.

Added selectable texture export resolutions.

Added automatic texture set recognition.

Added configurable texture material prefixes.

Improved asset organisation.

Retained the existing decal export workflow.

Retained UE5.5 compilation dependency fixes.

Known Limitations

CoDExport is currently under active development.

Complex Unreal Engine shaders may not translate perfectly into BO3 materials.

Procedural and scene-dependent material effects may require manual adjustments.

Generated height maps are approximations of surface depth.

Decals are converted into flat textured geometry rather than conforming to surrounding geometry.

Nanite meshes may export their fallback render geometry.

Skeletal meshes and animations are not currently supported.

Instanced static meshes and dedicated collision mesh exporting are not currently supported.

Static mesh exporting currently uses UV channel 0.

Additional material maps may require manual assignment in APE.

Surface prediction is based on asset naming and may occasionally require correction.

Compatibility with Unreal Engine versions other than 5.5 is not guaranteed.

The latest features require further runtime testing in Unreal Engine and BO3 Mod Tools.

Please report any bugs, compilation errors or incorrectly exported assets through the GitHub Issues page.

Disclaimer

CoDExport is an unofficial community-developed tool and is not affiliated with Epic Games, Activision or Treyarch.

Users are responsible for ensuring they have permission to export, modify and redistribute any assets processed using this plugin.
