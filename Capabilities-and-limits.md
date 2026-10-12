# Current capabilities and limits

Snapshot reviewed on 12 October 2026. Follow [Issues](https://github.com/glaucia86/revelumo/issues) and [pull requests](https://github.com/glaucia86/revelumo/pulls) for later changes.

## Implemented

- Import JPEGs by reference, individually or in batches; per-file results and persistent thumbnails.
- Browse a paginated library; rate photos with stars and flags, and filter them.
- Locate an original moved on disk by matching its SHA-256 identity. This preserves the catalog entry. Native/visual Windows acceptance remains open in [#4](https://github.com/glaucia86/revelumo/issues/4).
- Adjust exposure with autosave and persistent exposure-only undo/redo, retaining the latest 100 steps per photo.
- Adjust relative JPEG white balance (temperature and tint), preserving the existing exposure-history semantics. These are relative controls, not calibrated Kelvin. See [#17](https://github.com/glaucia86/revelumo/issues/17).

## Limits that matter

- JPEG intake is limited to 32 MiB and 40 megapixels per file, subject to current validation.
- The editing preview is a reduced sRGB derivative, up to 2048 px on its longest side. It is not full-resolution export.
- The catalog is not a backup. Keep independent backups of photographs and catalog data.
- A process interruption recovers what was actually persisted; unsaved changes may be lost.
- The app interface is currently Portuguese. English and Spanish READMEs do not mean in-app language switching is implemented.
- Cropping, JPEG export, the Cobre redesign and in-app translations are tracked separately in the [[Roadmap]]. Do not treat open PRs as released features.
- RAW and HEIC are not integrated. The RawTherapee spike did not choose an engine.
- No public release, installer or validated macOS distribution exists yet. Package folders produced by Electron Forge are development builds, not installers.

## Testing is not a support guarantee

CI covers Windows and Ubuntu core tests, type checking and packaging. Packaged Electron scenarios run on Windows; additional Linux visual tests cover particular historical snapshots. Synthetic fixtures and replaced native dialogs have explicit limitations. Native Windows dialogs, screen readers, real-camera breadth, macOS and the 8 GB/no-dedicated-GPU target need further validation.

For exact commands, revisions, skips and limits, consult [CI documentation](https://github.com/glaucia86/revelumo/blob/main/docs-agents/ci.md), [Actions](https://github.com/glaucia86/revelumo/actions) and the linked issue evidence.

[[Home]] · [[Roadmap]] · [[Experiments]]