---
name: inventor-dev
description: Master skill for Autodesk Inventor secondary development with C#. Routes Add-In, modeling, assembly, drawing, annotation, BOM, UI, deployment, and troubleshooting tasks to focused skills.
license: Apache-2.0
---

# Inventor C# Secondary Development

This is the master skill for this repository.

Use it for in-process Autodesk Inventor C# Add-In development only.

## Scope

Included:
- C# project and Inventor SDK setup;
- ApplicationAddInServer lifecycle;
- registry-free .addin deployment;
- COM interop and namespace conflicts;
- documents, units, transactions;
- geometry selection and persistent references;
- sketches and work geometry;
- part features;
- sheet metal;
- assemblies;
- drawing views;
- automatic dimensions;
- drawing annotations;
- BOM, PartsList, iProperties, material, and mass;
- Ribbon UI and events;
- import/export;
- performance and reliability;
- troubleshooting.

Excluded:
- MCP servers;
- standalone automation EXEs;
- AI chat architecture;
- Fusion 360 API.

## Load focused skills

Always load only the focused skills required for the task. This checkout contains 20 focused skills plus this master (21 total). If installing as an Agent Skill folder, clone the whole repository into a directory named `inventor-dev` so the master name and directory agree. Do not install the root file alone if you need its local routes.

| Task | Skill |
| --- | --- |
| API object entry point / class lookup | [api-map](skills/api-map/SKILL.md) |
| target framework, references, x64, WPF | [project-setup](skills/project-setup/SKILL.md) |
| Activate/Deactivate/AddInServer | [addin-lifecycle](skills/addin-lifecycle/SKILL.md) |
| .addin/install/uninstall/deployment | [installation-deployment](skills/installation-deployment/SKILL.md) |
| Path/File/Application/COM/thread conflicts | [com-interop-conflicts](skills/com-interop-conflicts/SKILL.md) |
| documents/units/transactions/save/update | [documents-units-transactions](skills/documents-units-transactions/SKILL.md) |
| selection/reference keys/AttributeSets | [geometry-selection-references](skills/geometry-selection-references/SKILL.md) |
| sketches/profiles/work planes | [sketch-modeling](skills/sketch-modeling/SKILL.md) |
| extrude/revolve/sweep/loft/hole/etc. | [part-features](skills/part-features/SKILL.md) |
| sheet metal/flat pattern | [sheet-metal](skills/sheet-metal/SKILL.md) |
| occurrences/constraints/proxies | [assembly](skills/assembly/SKILL.md) |
| drawing sheet/templates/borders/tables | [drawing-sheets-tables](skills/drawing-sheets-tables/SKILL.md) |
| drawing view creation/layout | [drawing-views](skills/drawing-views/SKILL.md) |
| automatic dimensions | [drawing-dimensions](skills/drawing-dimensions/SKILL.md) |
| notes/balloons/center marks/GD&T | [drawing-annotations](skills/drawing-annotations/SKILL.md) |
| BOM/PartsList/iProperties/material/mass | [bom-properties](skills/bom-properties/SKILL.md) |
| Ribbon/buttons/events/WPF | [ribbon-events](skills/ribbon-events/SKILL.md) |
| STEP/DWG/DXF/PDF/translators | [import-export](skills/import-export/SKILL.md) |
| slow/unstable batch automation | [performance-reliability](skills/performance-reliability/SKILL.md) |
| unknown build/load/API failure | [troubleshooting](skills/troubleshooting/SKILL.md) |

## Version baseline

Autodesk Inventor 2025 and later moved Inventor Add-In templates to .NET 8.

For Inventor 2025+:
- prefer net8.0-windows;
- use Visual Studio 2022 17.8+;
- build x64;
- use the Autodesk Inventor Add-In template/SDK for the installed target version.

For Inventor 2024 and earlier:
- use the runtime/framework target supported by that release's Autodesk SDK/template;
- net48 is a common legacy target, but it must not be forced onto newer releases without validation.

If one product supports both runtime generations, share core source where practical but produce target-specific Add-In builds/manifests.

## Mandatory rules

### 1. Check document type

Use `ActiveDocument` for the active top-level document and `ActiveEditDocument` for the document being edited in place. Check the chosen document for null and the expected type before casting.

### 2. Respect Inventor database units

Do not assume millimeters because the UI displays millimeters.

Use UnitsOfMeasure. Database length is centimeter and database angle is radian.

### 3. Qualify conflicting types

High-frequency collisions:

~~~csharp
using IOPath = System.IO.Path;
using IOFile = System.IO.File;
using InventorPath = Inventor.Path;
using InventorApplication = Inventor.Application;
using WpfApplication = System.Windows.Application;
using InventorTransaction = Inventor.Transaction;
~~~

Use System.IO.Path for files and Inventor.Path for sweep/model paths.

### 4. Keep Inventor COM objects on the Inventor thread

Never put live Inventor API objects in Task.Run. Do not assume an arbitrary async continuation is the Inventor UI thread; marshal explicitly and revalidate the target document before applying the DTO plan.

Extract plain DTOs first, compute off-thread only when useful, then apply mutations back through the Inventor context.

### 5. No empty catches

Never use catch { } around Inventor operations.

At minimum record operation, HRESULT, document, semantic entity, and inputs.

### 6. Prefer semantic identity over collection indexes

Do not persist Faces.Item(3), Edges.Item(8), Occurrences.Item(2), or similar as stable identity.

Prefer:
- AttributeSets/product IDs;
- ReferenceKey;
- owning feature;
- geometry signature;
- tolerance-based fallback.

### 7. Separate extraction, planning, and mutation

For complex automation:

~~~text
Inventor COM extraction
    -> plain C# DTOs
    -> deterministic analysis/layout
    -> final operation plan
    -> Inventor COM mutation
    -> one controlled update/validation
~~~

This architecture improves speed, determinism, diagnostics, and testability.

### 8. Drawing automation must be deterministic

For automatic dimensions:
- extract once;
- classify once;
- create semantic required dimensions;
- deduplicate;
- assign top/bottom/left/right;
- assign offset layers;
- solve spacing/collisions;
- commit once.

Do not use unbounded candidate-pool retries.

For a stepped shaft, dimension adjacent shoulder stations plus one overall length.

### 9. Keep model data and drawing presentation separate

Material, mass, BOM, PartsList, and displayed cells are not interchangeable.

Do not make a calculated PartsList value editable merely because it is visible.

### 10. Keep Add-In identity stable

The AddInServer Guid, .addin ClassId/ClientId, command InternalName values, and persisted UI identity must be managed deliberately.

## Before modifying a project

Inspect:
- target Inventor version;
- target framework;
- x64 setting;
- Inventor interop reference;
- existing AddInServer Guid;
- .addin manifest;
- deploy directory;
- current document/API layer;
- whether the project already has compatibility abstractions.

Preserve working architecture unless the task explicitly requires refactoring.

## Before considering a task complete

Validate:
- clean build;
- Add-In loads from a clean Inventor start;
- no new compiler warnings;
- wrong document type is handled;
- transaction aborts on failure;
- rerun does not duplicate generated artifacts;
- no empty catch blocks;
- no accidental Path/File/Application ambiguity;
- no background Inventor COM access;
- output is correct in the target Inventor version;
- deployment package contains the current DLL and dependencies.

## Evidence and execution boundary

These are development instructions, not a bundled Inventor runtime. Prefer a scratch/copied project for mutation tests; do not save, overwrite, delete, deploy machine-wide, bypass trust settings, or modify user-managed drawing data without explicit authorization for that action. Report static inspection/build, offline algorithm tests, and actual Inventor runtime validation separately. If Inventor is unavailable, provide the exact remaining manual test and do not claim a live pass.

Official starting points: [Inventor API help](https://help.autodesk.com/view/INVNTOR/2026/ENU/), [Add-In development](https://help.autodesk.com/cloudhelp/2026/ENU/Inventor-API/files/CreatingAnAddIn_Overview.htm), [runtime migration](https://help.autodesk.com/cloudhelp/2026/ENU/Inventor-API/files/PortToNetCore_Overview.htm). These are versioned references, not promises of API availability on older installations. [Apache-2.0 license](LICENSE).
