# RawTherapee CLI investigation

**Outcome: continue bounded investigation; no RAW engine selected.** This reviewed English summary preserves the meaning and limits of the original Portuguese report. It is not a new experiment or a claim of RAW support in Revelumo.

## Provenance

- Work: [issue #14](https://github.com/glaucia86/revelumo/issues/14), integrated through [PR #21](https://github.com/glaucia86/revelumo/pull/21).
- Immutable source revision: f6dd8fd5ffc28b6d94162b71bb8c8d8ba2cbbdf7.
- [Original full report](https://github.com/glaucia86/revelumo/blob/f6dd8fd5ffc28b6d94162b71bb8c8d8ba2cbbdf7/evidence/rawtherapee-cli-windows/report.md), retained unchanged.
- [Input manifest and license evidence](https://github.com/glaucia86/revelumo/blob/f6dd8fd5ffc28b6d94162b71bb8c8d8ba2cbbdf7/evidence/rawtherapee-cli-windows/manifest.json).
- [Full historical report in the Wiki](RawTherapee-CLI-original-report), archived in Portuguese on 12 October 2026 with evidence links pinned to the source revision.
- Summary reviewed 12 October 2026. Scripts, logs, manifests and licensing evidence remain in the repository; the original report also remains accessible through Git history.

## Scope and environment

RawTherapee 5.13 Windows x86_64 was tested with one individually CC0-licensed Nikon D200 NEF from raw.pixls.us (sample 8079). The machine ran Windows 11 Pro for Workstations on an i7-12700H, with about 34 GB reported RAM. This was not an 8 GB test.

The sample had SHA-256 b0800a1166b952430b255600373573e1d528adf8de98857781e06a98472b3c35 before and after conversions and error tests. No personal photographs were used.

## Observed result

Two sequential conversions produced viewable 3891 × 2608 JPEG derivatives. Elapsed times were 1.987 s and 1.807 s; peak Windows working set was approximately 494 MB. The installed component occupied 232,224,849 logical bytes, including its uninstaller. These measurements are not exclusive physical RAM, allocated disk size or a statistical benchmark.

The derivative was visually inspected as a recognizable landscape. It was darker/more contrasty than the camera preview; aesthetic or colorimetric equivalence was not established. Its ICC matched the installed RTv4_sRGB profile byte for byte. No calibrated display, color target or broad camera/orientation matrix was tested.

## Important findings

- An existing output is skipped with exit code zero. A future adapter must verify output creation rather than trusting the code alone.
- Full JPEG files differed between runs because EXIF DateTime changed; the codestream was identical. Byte-for-byte file determinism was not established.
- Missing input, truncated input and invalid output-parent cases produced recorded failures without changing the original.
- Both CLI processes exited. This does not prove long-duration leak freedom or future app resource behavior.
- Processing was local under the environment's restricted network. Physical network disconnection and socket capture were not tested; complete offline behavior remains unverified.

## Reproduction and licensing

Use the [original report's exact commands](https://github.com/glaucia86/revelumo/blob/f6dd8fd5ffc28b6d94162b71bb8c8d8ba2cbbdf7/evidence/rawtherapee-cli-windows/report.md#reprodução), [positive runner](https://github.com/glaucia86/revelumo/blob/f6dd8fd5ffc28b6d94162b71bb8c8d8ba2cbbdf7/evidence/rawtherapee-cli-windows/run-spike.ps1) and [error runner](https://github.com/glaucia86/revelumo/blob/f6dd8fd5ffc28b6d94162b71bb8c8d8ba2cbbdf7/evidence/rawtherapee-cli-windows/run-errors.ps1). The positive runner requires a fresh experiment directory and checks the fixture hash. It does not install software or accept terms.

RawTherapee is GPL-3.0-or-later with additional component notices. This investigation did not approve redistribution or determine future bundling compatibility. Revelumo's MIT license does not relicense RawTherapee. The historical installation required explicit authorization; its unexpected administrative uninstall entry was reported and accepted before continuation. No further system changes are implied by this page.

## What remains unknown

Other camera families, portrait orientations, RAW variants, macOS/Linux, physical offline operation, calibrated color, cancellation/timeouts, prolonged retention and the 8 GB target remain unverified. CI for Revelumo does not validate this external CLI.

Next research should broaden individually reusable samples and examine orientation/crop, color, cancellation, resources and deterministic recipe behavior. No RAW engine, new dependency or product integration was selected.

[[Experiments]] · [[Roadmap]] · [[Home]]