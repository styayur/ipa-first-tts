# Third-party components

## v0.2.0-alpha.1 catalog and native palette

`windows-sys` 0.61.2 and `windows-link` 0.2.1 are MIT OR Apache-2.0 bindings to
Windows OS APIs. They add no WebView/GUI framework or TTS runtime to the palette.
Unicode 17.0.0 names/data and CLDR 47 references retain Unicode-3.0; the unchanged
license is in `licenses/upstream/Unicode-3.0.txt`. First-party catalog selection,
labels and aliases are CC BY 4.0. No IPA chart image, audio or third-party font
is redistributed. See [data provenance](docs/data-sources.md).

`licenses/rust-dependencies.json` lists the packages in `Cargo.lock` and their
license expressions. The upstream license and notice files are in
`licenses/rust/`. For alternative licenses, permissive MIT/Apache/Zlib options
are available; dual obligations such as Unicode/ISC notices are retained.
The r-efi upstream crate places its license/copyright text in AUTHORS, retained
unchanged. Metadata includes target/build dependencies, not just linked runtime
code; the inventory is not a claim all packages ship in the light executable.

`third_party/sherpa-onnx-sys` preserves Apache-2.0 version 1.13.8 source and native
ABI, with only its Cargo ZIP build dependency updated to 9 (deflate only).
See its PATCH.md. Build-download TLS dependencies were updated to address nine
inherited advisories; no ignores or safety-threshold changes were used. Native
sherpa DLLs remain the matching official unmodified 1.13.8 binaries.

The model-free palette source ZIP contains the tracked source and locked Rust
vendor dependencies, and builds with `cargo build -p ipa-palette --release
--offline --locked`. It does not need eSpeak/Kokoro native corresponding source
because they are not linked into the palette. A complete TTS binary distribution
additionally requires the native corresponding-source archive described below.
Candidate artifacts are local test materials; published versions/assets must be
checked against the actual Release listing and validation evidence.

## Existing Studio and native speech components

First-party components have the scoped licenses documented in
[licenses/README.md](licenses/README.md): GPL-3.0-or-later application, MPL-2.0
reusable crates, MIT automation and CC-BY-4.0 authored documentation. External
assets retain their original terms. Preserve upstream notices when redistributing
them. Upstream license texts and notices are copied **unchanged** into
`licenses/upstream/`; model-bundle LICENSE is also retained next to the model.

| Component | Upstream | License / notes |
|---|---|---|
| eSpeak-NG 1.52.0 | https://github.com/espeak-ng/espeak-ng | GPL-3.0-or-later; invoked as a separate executable. Check upstream source and distribution obligations. |
| sherpa-onnx 1.13.8 | https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8 | sherpa's own source is Apache-2.0. The TTS native DLL links GPL eSpeak-NG; the aggregate application is distributed under GPL-3.0-or-later, without relicensing upstream source. |
| Kokoro multi-lang v1.0 bundle | https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models | Bundle's LICENSE is Apache-2.0. eSpeak data and other bundled components retain their own terms. |
| ONNX Runtime 1.28.2 | https://github.com/microsoft/onnxruntime/tree/v1.28.2 | MIT plus upstream ThirdPartyNotices; use the DLLs shipped with the selected sherpa native bundle. |
| piper-phonemize fork | https://github.com/csukuangfj/piper-phonemize/tree/f3ff95afc03640bc1399e113e83361192a2fafb4 | MIT for its own source; links GPL eSpeak-NG. Also retains uni-algo notices. |
| eSpeak-NG linked inside sherpa | https://github.com/csukuangfj/espeak-ng/tree/ed530aa113046142eb5115cf2fc9157854d0ffe1 | GPL-3.0-or-later; separate from the v1.52.0 command-line executable. Source includes ucd-tools and generated-data inputs. |
| lessmsi 2.12.9 (setup only) | https://github.com/activescott/lessmsi | MIT. |

Rust dependency licenses and exact versions are available through Cargo.lock and
each crate's upstream manifest. Playwright/Chromium are optional development test
tools, not distributed or required by the application.

Additional native components (Kaldi decoder, kaldifst, OpenFst, kaldi-native-fbank,
KissFFT, simple-sentencepiece, nlohmann/json, hclust-cpp, Asio and websocketpp)
retain the notices in `licenses/upstream/`. Exact pinned versions, source URLs and
SHA-256 values are listed in [licenses/native-sources.json](licenses/native-sources.json).
They are build dependencies of the official sherpa native distribution; inclusion
of their source does not imply that the application enables unrelated ASR features.

## Corresponding source / rebuilding

Open the [release](https://github.com/styayur/ipa-first-tts/releases) matching
your binary. For the full application, download
`ipa-first-tts-<tag>-corresponding-source.zip`. For the standalone palette,
download `ipa-symbol-palette-<tag>-source.zip`. Keep the leading `v` in the tag.

The full application archive contains the first-party source used for the
executable, Cargo.lock, the unmodified vendored Rust dependencies, pinned
native source snapshots (including
both GPL eSpeak distributions), notices, and native upstream build scripts.
These materials are available without charge. Source links in native-sources.json
provide additional equivalent public download locations for the upstream source.

The native binaries are **unmodified official** sherpa 1.13.8 Windows x64 shared
MT Release files, and the eSpeak CLI is extracted **unmodified** from the official
1.52.0 MSI. Binary hashes are recorded in each package's `MANIFEST.json`.
Native source snapshots preserve original archives and symlinks; when rebuilding
on Windows, use a tar/extraction environment that supports upstream symlinks.

`SOURCE_BUILD.md` inside the source archive describes Rust offline builds using
the included matching native archive and rebuilding native DLLs via the pinned
sherpa CMake scripts (`SHERPA_ONNX_ENABLE_TTS=ON`, static CRT, shared libraries,
Release, PortAudio off). Native reconfiguration may fetch pinned non-system
build prerequisites and test dependencies according to upstream scripts; this
does not make application synthesis dependent on network access.

Kokoro weights and model data are third-party Apache/GPL materials as supplied
in their original bundle. No claims of ownership, model training or relicensing
are made. The included model is copied unchanged; only a runtime temporary copy's
voice metadata is adjusted, as described in models/README.md.

## Language mapping data and reference boundaries

The reusable mapping code is MPL-2.0; combined applications remain GPL.
CLDR 49 data is fixed to `96e54b273d2da4ec6fbad350ba19ff23fa24a588`, with
original `CLDR-49-LICENSE` under licenses/upstream and raw transform files under
crates/language-mapping/data/upstream. Its Unicode-3.0 grant covers data/software;
the separate restriction on the LDML specification publication is retained and
that publication is not copied. These are named bounded project subsets, not
complete ICU, Hepburn or ISO 9 conformance.

CMUdict is fixed to `74790861f652b15e4ac49015a90074ad62a27690`. The selected
443 spellings/all 549 distinct pronunciation variants and phone inventory retain
CMU's BSD-2-Clause notice (`licenses/upstream/CMUdict-LICENSE`). The project
ARPAbet adapter is explicit; dictionary P2G is finite exact candidate lookup.
IANA protocol registry records use its CC0-1.0 dedication; script-code facts use
Unicode's public ISO 15924 Registration Authority list. The CC0 legal text is
retained from SPDX license-list-data v3.27.0 at
https://github.com/spdx/license-list-data/blob/v3.27.0/text/CC0-1.0.txt .

Original registry descriptions/docs use CC-BY-4.0. Six independently attributed
Wiktionary pronunciation facts are test references, with per-entry URLs; any
copyrightable excerpts retain CC-BY-SA-4.0, and are not a production lexicon.
No CLTS/PHOIBLE inventory, Epitran map, IPA chart/font/audio, ALA-LC table or ISO
standard text is included. Their distinct reviewed scopes and licenses are in
docs/research/authority-sources.json. Public access alone is not redistribution
permission. No Python/ICU runtime or remote conversion service is introduced.

## Microsoft Visual C++ app-local runtime

Windows release packages also contain unchanged x64 `vcruntime140.dll`,
`vcruntime140_1.dll` and `msvcp140.dll` from Visual Studio 2022 Build Tools
14.44.35112's `VC/Redist/MSVC/.../x64/Microsoft.VC143.CRT` directory. They are
deployed next to the application and independent eSpeak CLI, not installed into
Windows. Copyright Microsoft Corporation; these proprietary system runtime
components retain Microsoft's license, not the project's GPL/MPL licenses.
The original license document is retained as
`licenses/upstream/msvc/Visual-C-Runtime-2015-2022-License-1.docx`.
See [Microsoft runtime terms](https://visualstudio.microsoft.com/license-terms/vs2022-cruntime/)
and [Microsoft's app-local redistribution guidance](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files?view=msvc-170).
Runtime file hashes are recorded in `MANIFEST.json`. Package maintainers must
use a licensed Visual Studio installation's redistributable directory and are
responsible for shipping runtime security updates. Source code for these system
runtime components is not provided by Microsoft in this release.
