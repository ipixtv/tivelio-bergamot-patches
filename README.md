# Tivelio — changes to Bergamot Translator and its dependencies

The Tivelio apps translate subtitles on the device with
[Bergamot Translator](https://github.com/browsermt/bergamot-translator) (Mozilla Public License 2.0).
The library shipped in the apps is built from the upstream sources at the commit below, with the
patches in this repository applied. They are published here so that anyone who receives the apps can
obtain the source of the modified files, as the MPL 2.0 asks (section 3.2).

## Upstream

- `browsermt/bergamot-translator` at commit `9271618ebbdc5d21ac4dc4df9e72beb7ce644774`
- its submodules `3rd_party/marian-dev` and `3rd_party/ssplit-cpp`, at the commits that revision pins

## Patches

| File | Applies in | What it changes |
|---|---|---|
| `bergamot.patch` | repository root (MPL-2.0) | frees the model file once its weights are extracted (one replica) |
| `marian-dev.patch` | `3rd_party/marian-dev` | builds for Android 7+, ARMv7, iOS and tvOS; lower memory use (weights moved instead of copied, workspace reserved in 16 MB steps) |
| `sentencepiece.patch` | `3rd_party/marian-dev/src/3rd_party/sentencepiece` | builds with recent clang |
| `simd_utils.patch` | `3rd_party/marian-dev/src/3rd_party/simd_utils` | two AArch64 guards in sse2neon |
| `ssplit.patch` | `3rd_party/ssplit-cpp` | passes the target to the bundled PCRE2 build; no PCRE2 JIT on iOS and tvOS |
| `cpuinfo.patch` | `3rd_party/marian-dev/src/3rd_party/ruy/third_party/cpuinfo` | recognises iOS and tvOS |

## Apply

From a folder that holds the six patches:

```sh
P="$PWD"
git clone https://github.com/browsermt/bergamot-translator.git bt
git -C bt checkout 9271618ebbdc5d21ac4dc4df9e72beb7ce644774
git -C bt submodule update --init --recursive --depth 1 3rd_party/marian-dev 3rd_party/ssplit-cpp
git -C bt apply "$P/bergamot.patch"
git -C bt/3rd_party/marian-dev apply "$P/marian-dev.patch"
git -C bt/3rd_party/marian-dev/src/3rd_party/sentencepiece apply "$P/sentencepiece.patch"
git -C bt/3rd_party/marian-dev/src/3rd_party/simd_utils apply "$P/simd_utils.patch"
git -C bt/3rd_party/ssplit-cpp apply "$P/ssplit.patch"
git -C bt/3rd_party/marian-dev/src/3rd_party/ruy/third_party/cpuinfo apply "$P/cpuinfo.patch"
```

Each patch stays under the licence of the project it modifies.
