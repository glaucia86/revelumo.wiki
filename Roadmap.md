# Roadmap

A direction, not delivery dates. Reviewed 12 October 2026. GitHub Issues are authoritative for current acceptance criteria and dependencies; a merged feature is not automatically a release.

## Integrated foundations

- Local JPEG catalog and batch library: [#2](https://github.com/glaucia86/revelumo/issues/2), [#3](https://github.com/glaucia86/revelumo/issues/3).
- Stars, flags and filters: [#5](https://github.com/glaucia86/revelumo/issues/5), [#13](https://github.com/glaucia86/revelumo/issues/13).
- Exposure/autosave and persistent exposure history: [#12](https://github.com/glaucia86/revelumo/issues/12), [#16](https://github.com/glaucia86/revelumo/issues/16).
- Relative JPEG white balance: [#17](https://github.com/glaucia86/revelumo/issues/17).
- CI and manual alpha preparation: [#7](https://github.com/glaucia86/revelumo/issues/7), [#8](https://github.com/glaucia86/revelumo/issues/8). The latter delivered a checklist and changelog, not a release.

## Implemented with acceptance work remaining

[Relocation #4](https://github.com/glaucia86/revelumo/issues/4) is integrated. Native/visual Windows validation remains open; this does not mean relocation is absent.

## In progress

- [Non-destructive JPEG crop #18](https://github.com/glaucia86/revelumo/issues/18): free/original aspect ratio, apply/cancel/reset, preserving originals and existing adjustments.
- [Safe JPEG export #19](https://github.com/glaucia86/revelumo/issues/19): one image, original resolution, quality 90, sRGB, new output only, retaining authorship/copyright and stripping GPS. Integration and validation remain pending.
- [Cobre library #29](https://github.com/glaucia86/revelumo/issues/29), implemented through [PR #33](https://github.com/glaucia86/revelumo/pull/33): check the PR for its latest review/merge state.

## Next, respecting dependencies

- [Catalog language selection #30](https://github.com/glaucia86/revelumo/issues/30) follows the Cobre shell. Preference/dictionary modules can be prepared independently.
- [Cobre editor #31](https://github.com/glaucia86/revelumo/issues/31) depends on the shared visual foundation and final WB/crop controls; coordinate the export entry point.
- [Editor translation #32](https://github.com/glaucia86/revelumo/issues/32) depends on language infrastructure and final adjustment contracts. Coordinate presentation changes with #31 without inventing a functional dependency.

## Research, not promised features

- [RawTherapee CLI #14](https://github.com/glaucia86/revelumo/issues/14): bounded experiment completed; no RAW engine selected or integrated. [[Results|RawTherapee-CLI-investigation]].
- [HEIC feasibility #15](https://github.com/glaucia86/revelumo/issues/15): investigation still open.
- TIFF, batch adjustments and broader RAW support need separate decisions and validated slices. HDR and HEIC export are outside the first MVP.

## A testable first prerelease

A proposed coherent milestone is import → organize → adjust → export a new JPEG → reopen, after crop/export integration and verification. This is a proposal, not an issued version or a promised date.

Before publication: select an exact integrated SHA; pass its CI; test the actual distribution artifact; reconcile package/lockfile/changelog versions; record tested platforms, known limitations and checksums; complete the explicit release approval. The existing proposed name is 0.1.0-alpha.1. No version bump or tag is implied by this Wiki.

If only source is validated, label the result a source prerelease. Do not advertise .exe installers, .dmg images or Linux packages until those assets really exist and have been tested. See [manual release policy](https://github.com/glaucia86/revelumo/blob/main/docs-agents/versioning.md).

[[Home]] · [[Capabilities and limits|Capabilities-and-limits]] · [[Experiments]]