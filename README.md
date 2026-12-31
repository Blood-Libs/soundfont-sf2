# `soundfont_sf2` — Pure Blood Zero-Alloc SoundFont 2.01 / 2.04 (`.sf2`) Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/soundfont-sf2@v0.1.0 --name soundfont_sf2` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream credits.
