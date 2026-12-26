# MNO as a WebCLAP

module.wasm is built from the original's sources, with circuit-forge's threaded toolchain in place of the original's own WCLAP target.
clap-wrapper, CHOC's web view and the native formats are not in it. `char-clap-template` is a submodule here because the original's CMakeLists.txt
downloads it at build time.

- Changes to the original's sources: `IBMPlexMono-400.woff2` and `IBMPlexMono-500.woff2` in `resources/page/fonts/` are now the unmodified Regular and Medium of
  IBM's release `@ibm/plex-mono@1.1.0`. They were subsets of 229 characters, and the font's licence reserves the name "Plex" for unmodified versions.
- Sound: identical to the bit to the author's own WCLAP of v1.1.0, in fixed and random scenes at 44.1 and 48 kHz and in all six presets. States are the same bytes.
- Editor: compared with `docs/screenshot-light.png` and `docs/screenshot-dark.png` of the original. It follows the browser's light or dark scheme.
- The plugin calls itself version 1.0.0, as in the original. The bundle has the version of the tag, 1.1.0.

Doesn't work or differs:

- The six factory presets are offered through CLAP's preset discovery only, as in the original. A host without it doesn't show them, and the page has no menu for them.
- States and parameter ids of the older MNO in the author's char-wclaps repository are different ones. v1.1.0 doesn't read them, natively neither.
