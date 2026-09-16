# Widget DSL Spec

This file is the syntax reference for this skill.
For the supported widget catalog, blueprint metadata, property whitelist, and text/localization support surface, see `support-surface.md`.

Behavior baseline: WidgetSemanticBridge 1.10.1, including the explicit-reset, asset-scoped track-reference, and tick-resolution migration fixes.

## Format

- file extension: `.widgetdsl`
- style: indentation-based DSL
- do not use JSON, YAML, XML, `schema`, or `end` markers

## Core Blocks

- blueprint interface declaration:

```text
implements "UserObjectListEntry"
```

- parent Widget Blueprint / UserWidget class:

```text
parent_class "/Game/UI/WBP_UIBase.WBP_UIBase_C"
```

- designer preview size:

```text
design_size "1280,720"
```

- widget declaration:

```text
WidgetName WidgetType
```

- widget property:

```text
key "value"
```

- safe editable native-property fallback:

```text
ExactNativePropertyName "UnrealExportText"
FixedNativeArray[0] "UnrealExportText"
```

Direct native properties are valid under a widget and inside its `slot` block. Their names are exact and case-sensitive. Values use Unreal's readable property export-text format, escaped as normal DSL quoted strings. Prefer a stable semantic key when one exists; if both forms address the same native value, the semantic key wins.

Canonical export emits this fallback only for editable properties that are not already reproduced by explicit semantic keys and that survive an exact text export/import comparison. It excludes delegates, widget/slot/tree structural references, instanced subobjects, transient or deprecated fields, and other unsafe/non-lossless values. Preserve exported fallback lines. Do not invent one unless the exact native property, editability, safety, and Unreal text value have been verified against the target class.

- slot block:

```text
slot
  key "value"
```

- animation block:

```text
animation "AnimName"
  tick_resolution "24000/1"
  display_rate "60/1"
  playback_range "-0.25,1.5"
  track WidgetName
    property_path
      0 "value"
      0.25 "value"
```

`tick_resolution` and `display_rate` use positive rational frame rates in `Numerator/Denominator` form. `playback_range` uses `StartSeconds,EndSeconds` and names the first and last playable times, including both endpoints. `duration` is the zero-start shorthand and cannot be declared together with `playback_range`.

- opaque track reference exported from an existing WBP:

```text
animation "AnimName"
  track_ref "track_4f2d..."
    name "MovieSceneStringTrack_0"
    type "/Script/MovieSceneTracks.MovieSceneStringTrack"
    binding "widget"
    target "WidgetName"
```

`binding` is exactly `root`, `widget`, or `slot`. A root reference omits `target`; widget and slot references require a target widget name. `track_ref` is not a payload: it resolves the original track only while overwriting the WBP from which it was exported.

Reference IDs include the source WBP object path. Re-export the source WBP after upgrading from older unscoped IDs or after moving/renaming the asset. A duplicated WBP needs its own fresh export; matching local animation/track names do not make references transferable. An unresolved reference fails persistent import with `track_ref_not_found` before the widget tree or animations are rebuilt. Do not remove an unresolved reference merely to make validation pass if the track should remain.

- grouped animation path:

```text
animation "AnimIntro"
  track TxtTitle
    color_and_opacity
      r
        0 "1"
        0.25 "0.5"
      a
        0 "0.25"
        0.25 "1"
```

## Escaping

Quoted strings support:

- `\\n`
- `\\r`
- `\\\"`
- `\\\\`

## Canonical Rules

- ordinary WBP export omits default-valued widget and slot properties; validation/preview/stabilization retains explicitly authored defaults so a later incremental import can reset existing state
- to reset a reused widget or slot, keep the declaration even when it equals the default, such as `render_opacity "1"`, `is_variable "false"`, or slot `zorder "0"`; removing the declaration retains the existing value
- animation export omits the default `tick_resolution` of `60000/1` and default `display_rate` of `20/1`
- animation export omits an inferred zero-start playback range, uses `duration` for a longer zero-start range, and uses `playback_range` when the start is non-zero or the range clips keyed content
- stabilization preserves explicit animation timing overrides that ordinary export would omit; `duration` may normalize to an equivalent `playback_range` or vice versa, but never keep both
- export uses exact native property names directly only for safe editable values not fully represented by emitted semantic keys
- reflected fallback properties are sorted by key within each widget/slot after semantic properties; older files may change order once on re-export without changing any values, and semantic properties retain their exporter-defined order
- export emits supported blueprint metadata before the root widget in this order: `parent_class`, `design_size`, `implements`
- `parent_class` defaults to `/Script/UMG.UserWidget`, so canonical export omits that default
- `design_size` exports only when the Widget Blueprint uses a custom designer size
- `is_variable` defaults to `false`, so ordinary export only emits `true`; an explicit reset may retain `false` in stabilized DSL
- use stable widget names
- keep indentation consistent
- keep the simplest import-safe widget tree that satisfies the request
- never emit Base64/native animation snapshots
- preserve an existing `track_ref` block when its opaque track should remain; deleting the block intentionally deletes that track on import
- do not invent a `track_ref` for a new asset because no original WBP track exists for its ID to resolve

## Import Merge Semantics

- the widget tree is fully synchronized: a widget omitted from DSL is deleted from the WBP
- a same-name, same-class widget object is reused; only explicitly declared widget properties are overwritten
- direct native property declarations participate in the same incremental merge; explicit semantic keys are applied afterward and take precedence
- omitted/unsupported properties, delegates, instanced subobjects, and compatible omitted slot state remain intact on a reused widget
- renamed widgets and class changes create replacements instead of inheriting old object state
- animation structure is fully synchronized: animations, bindings, tracks, and semantic sections omitted from DSL are deleted
- a retained `track_ref` preserves the referenced original track's internal sections, keys, channels, and properties; its DSL `binding` and `target` control where the track is restored
- when `tick_resolution` changes, referenced native tracks migrate keys, section bounds, easing, pre/post-roll, and retained playback ranges to the new timebase; float/double tangents and weights preserve the curve subject to destination-tick rounding
- readable semantic/reflected DSL keys and ranges remain expressed in seconds; do not manually rescale their times when changing `tick_resolution`

## Mapped File Lifecycle

With the editor plugin active, manually saving a `/Game` Widget Blueprint auto-exports its mapped `.widgetdsl`, and deleting that WBP deletes the mapped DSL file. Preserve any unimported draft that must survive before saving or deleting its source asset.

## Rejected Legacy Syntax

Do not emit:

- `schema`
- `widget_blueprint`
- `widget`
- `end`
- `prop`
- single-line `slot key value`
- `native_animation`
- `native_metadata`

## Minimal Layout Example

```text
implements "UserObjectListEntry"

CvsRoot CanvasPanel
  TxtTitle TextBlock
    text "Hello World"
    font_size "24"
    is_variable "true"
    slot
      offsets "40,32,320,48"
```

## Blueprint Metadata Example

```text
parent_class "/Game/UI/WBP_UIBase.WBP_UIBase_C"
design_size "1280,720"

Root CanvasPanel
  Title TextBlock
    text "Parented"
```

## Nested UserWidget Example

```text
Root CanvasPanel
  Entry UserWidget
    widget_class "/Game/UI/WBP_InventoryEntry.WBP_InventoryEntry_C"
    slot
      offsets "40,32,320,64"
```

## Minimal Animation Example

```text
animation "AnimIntro"
  tick_resolution "24000/1"
  display_rate "60/1"
  playback_range "-0.25,1"
  track TxtTitle
    render_opacity
      0 "0" Constant
      0.25 "1"
    render_transform
      translation.y
        0 "20"
        0.25 "0" CubicAuto
```
