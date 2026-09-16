# DSL Generation

Use this step to create or edit a `.widgetdsl` draft.

## Goal

Turn the analyzed design brief into the smallest import-safe DSL draft that stays inside the current support surface and follows `project-rules.md`.

## Inputs

- the design brief from `design-analysis`
- the freshly exported canonical `.widgetdsl` file, if this edits an existing mapped WBP
- `spec.md`
- `support-surface.md`
- `project-rules.md`
- `examples.md`, when shape or naming is unclear

## Existing-WBP Freshness Preflight

Complete this preflight before design analysis and before changing a `.widgetdsl` file that maps to an existing Widget Blueprint:

1. Resolve the exact source WBP from the DSL path by using the mapping rules in `project-rules.md`.
2. Check whether the mapped DSL contains or may contain manual changes that have not been imported into that WBP. Inspect the working-tree diff and the current work context; do not treat a clean timestamp alone as proof.
3. If unimported DSL work exists or freshness cannot be established, preserve the DSL or its diff and resolve which side is authoritative before continuing. Never let an export silently overwrite that work.
4. Once overwrite is safe, export that exact source WBP to its auto-mapped DSL path with `Export To Widget DSL` from the Content Browser or the single-asset export in the Widget Semantic Bridge panel. A confirmed auto-export produced by saving that exact current WBP immediately before the edit also satisfies this step.
5. Read and edit only the newly exported canonical DSL. Keep `track_ref` values only from this same-WBP export; never reconstruct or copy them from another asset. Fresh export is also required after moving/renaming/duplicating a WBP or upgrading from older unscoped reference IDs; see [spec.md](spec.md).

Skip this preflight only when the mapped WBP does not exist and the DSL intentionally creates a new asset. `validate`, `preview`, and `stabilize` canonicalize the DSL through a transient WBP; they do not refresh state from an existing mapped source WBP and cannot replace this export.

This is a destructive-sync guard: importing a stale tree or animation structure can delete WBP widgets, animations, bindings, tracks, or sections that are absent from the DSL. Incremental same-name/same-class property merging does not protect those structures.

## Flow

1. For an existing mapped WBP, require the freshness preflight above to have completed without an unresolved conflict.
2. Start from the widget tree and animation plan from `design-analysis`.
3. Emit only listed semantic keys/paths or exact native property names verified under `support-surface.md` rules.
4. Omit unnecessary defaults for new widgets. For reused widgets and slots, retain explicit defaults needed to reset existing state; deleting a property line preserves its current value. Keep the complete intended tree and animation structure.
5. Keep file names, widget names, and animation names stable and readable by following `project-rules.md`.
6. Choose the draft path by following `project-rules.md`.
7. Save the draft and pass it to `dsl-validation`.
8. If validation fails, rewrite the same file from the commandlet issues.

## Lookup Order

1. Check `spec.md` for syntax and canonical shape.
2. Check `support-surface.md` for allowed widgets, semantic properties, slots, animations, and native editable-property fallback rules.
3. Check `project-rules.md` for file naming, widget naming, animation naming, and output placement.
4. Check `examples.md` for a known-good shape.
5. If the exact key or path is still unclear, inspect the repository implementation or tests.

## Rules

- use indentation-based DSL only
- root line: `CvsRoot CanvasPanel` for generated page DSL unless an existing file must preserve a different root name
- full-screen page DSL should follow UMG Designer `Fill Screen`: omit custom `design_size` unless the request explicitly needs one, keep `CvsRoot` as the viewport root, and give first-level background or main-frame children `anchors "0,0,1,1"` with zero offsets when they should fill the screen
- property line: `key "value"`
- preserve exported exact native property lines; create a new one only after verifying the exact reflected property, safety flags/type, and Unreal export-text value
- escape strings with `\\n`, `\\r`, `\\\"`, and `\\\\`
- do not emit `schema`, `widget`, `end`, YAML, JSON, or speculative syntax
- do not guess enum values, native property names, slot keys, Unreal property-text values, or animation paths
- do not emit unsupported resource, material, or object animation paths

## Strategy

- prefer the simplest supported widget tree
- preserve semantic region containers from `design-analysis`; simple means low-noise, neither flat nor deeply nested
- for full-screen pages, put viewport-filling behavior on top-level slot anchors and offsets, then handle content margins and panel widths inside grouped containers
- do not use whole-page `render_scale`, root pivot changes, or root-level fixed offsets to repair a full-screen layout; correct the slot anchors, fill behavior, padding, and internal container sizing
- avoid placing unrelated controls as siblings under `CvsRoot` or a single catch-all container when a functional grouping container would make the UMG hierarchy clearer
- collapse redundant one-child wrappers unless they are needed for slot behavior, sizing, visual background, clipping, or a named reusable/semantic boundary
- do not default to `Border` for every group. Use layout panels for layout-only structure, `Image` for childless decorative/background rectangles, `SizeBox` for sizing constraints, and `Border` only for visible framed/skinned single-child containers that need `brush_tint`, `padding`, or child alignment
- prefer supported fallback over speculative parity
- if a requested feature is blocked or excluded, leave it out and state the fallback
- treat this file as a draft until `dsl-validation` imports it and stabilizes it

## Rule

`dsl-generation = produce the smallest supported DSL draft, then hand it to dsl-validation.`
