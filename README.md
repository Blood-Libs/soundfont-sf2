# `soundfont_sf2` — Pure Blood Zero-Alloc SoundFont 2.01 / 2.04 (`.sf2`) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/soundfont-sf2/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/soundfont-sf2/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/soundfont-sf2@v0.1.0 --name soundfont_sf2`
> **Docs & Benchmarks:** [blood-libs.github.io/soundfont-sf2/](https://blood-libs.github.io/soundfont-sf2/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.094 ms | 0.120 ms | **Blood 1.27× faster** |
| WASM32 `Oz` gz | 6.8 KiB | 24.2 KiB | -72% |
| Native ELF / RSS | 165.8 KiB / 1876 KiB | 339.9 KiB / 2232 KiB | -51% ELF |
| LLVM Tests | 31/31 passed (1.10s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec, preset/instrument zone resolver, and canonical
writer for **Creative Labs SoundFont 2.01 / 2.04 (`.sf2` RIFF `sfbk`)** synthesizer sample
banks in pure **Blood `v0.0.26`**, inspired by `PolyMeilex/OxiSynth` (`soundfont 0.1.0`).

## Features

- **Zero-Alloc RIFF `sfbk` Framing (`riff.blood`):**
  - `@derive(Copy)` `Sf2View` over `[u8]` with even-byte RIFF padding validation, bounds checks,
    and direct slices for `INFO`, `sdta` (`smpl` 16-bit LE + optional `sm24` 8-bit LSB for
    24-bit samples), and all 9 `pdta` Hydra sub-chunks (`phdr`, `pbag`, `pmod`, `pgen`, `inst`,
    `ibag`, `imod`, `igen`, `shdr`) — proven at **`@budget(max_heap_allocs: 0)`**.
- **Complete `INFO` Sub-Chunks (`info.blood`):**
  - `ifil` (`SoundFontVersion` major.minor), `isng`, `INAM`, `irom`, `iver`, `ICRD`, `IENG`,
    `IPRD`, `ICOP`, `ICMT`, `ISFT` with zero-copy NUL-trimmed views.
- **All 9 Hydra (`pdta`) Record Codecs & Streaming Iterators (`hydra.blood`):**
  - `PresetHeader` (38B), `ZoneBag` (4B), `Modulator` (10B), `Generator` (4B, all 60 SF2 §8.1.2
    operators `0..=60` with `Range(lo, hi)`/`i16`/`u16` views), `Instrument` (22B), and
    `SampleHeader` (46B + `SampleLink` flags).
  - Terminal validation (`EOP`/`EOI`/`EOS`), monotonic bag/generator/modulator index checks,
    sample/loop bounds validation, and `@derive(Copy)` zero-alloc iterators (`PresetIter`,
    `ZoneIter`, `GeneratorIter`, `ModulatorIter`, `InstrumentIter`, `SampleHeaderIter`,
    `SamplePcmIter` for 16-bit and 24-bit `smpl`+`sm24` PCM).
- **Preset & Instrument Zone Resolver (`bank.blood`):**
  - Owned `SoundFont` model, `find_preset(bank, preset)`, and `resolve_zones(bank, preset,
    midi_key, midi_vel)` implementing SF2 §7.3 & §7.9 global vs local zones, `keyRange`/`velRange`
    filtering, instrument overrides, and additive preset generator inheritance.
- **Canonical `.sf2` Bank Writer (`writer.blood`):**
  - `Sf2Writer` emitting spec-compliant RIFF `sfbk` files (`INFO`, `sdta`/`smpl` + optional
    `sm24`, all 9 `pdta` chunks with `EOP`/`EOI`/`EOS` sentinels), 100% readable by upstream
    `soundfont 0.1.0`.

## Purity & Portability

- `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only).
- Runs identically on Native LLVM x86_64, Blood BIR VM, and freestanding
  `wasm32-unknown-unknown` (**0 host imports**).

## Installation

Add `soundfont_sf2` to your `package.blood`:

```blood
Package {
    name: "my_synth"
    src: "."
    deps: [
        Dep { name: "soundfont_sf2", git: "https://github.com/Blood-Libs/soundfont-sf2", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

```blood
let view: soundfont_sf2.Sf2View = soundfont_sf2.Sf2View.parse(sf2_bytes)?
let info: soundfont_sf2.InfoView = view.info()?
let pit: soundfont_sf2.PresetIter = view.presets()
loop {
    let .Some(preset) = pit.next() else { break }
    let zit: soundfont_sf2.ZoneIter = view.preset_zones(preset)
    let _ = (info.bank_name, preset.bank, preset.preset, zit.remaining())
}
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `soundfont` 0.1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10350013740023482452`), ABBA interleaving, and `5×` liveness gates. Full harness and all 212 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 209-soundfont-sf2 Benchmark Workload (SoundFont 2.01 `.sf2` RIFF `sfbk` Bank Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.094 ms/call | 0.120 ms/call | **Blood 1.27× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1876 KiB | 2232 KiB | -16% |
| **Native ELF binary** (stripped release) | 165.8 KiB | 339.9 KiB | -51% |
| **Release build time** (cold) | 2.3s | 2.9s | 1.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.096 ms/call | 0.124 ms/call | **Blood 1.29× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 20.7 KiB / **8.0 KiB** | 71.9 KiB / 25.2 KiB | -68% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 13.1 KiB / **6.8 KiB** | 59.1 KiB / 24.2 KiB | -72% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (1.10s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.27× faster natively** (`0.094 ms` vs `0.120 ms`) and **Blood is 1.29× faster in WASM32** (-72% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream credits.
