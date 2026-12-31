# Changelog

## `v0.1.0` — 2026-12-31

Initial pure-Blood (`v0.0.26`) release of `soundfont_sf2`:

- Zero-allocation RIFF `sfbk` framing (`Sf2View`), `INFO` metadata parser (`InfoView`), and
  all 9 Hydra (`pdta`) sub-chunk decoders + `@derive(Copy)` streaming iterators (`PresetIter`,
  `ZoneIter`, `GeneratorIter`, `ModulatorIter`, `InstrumentIter`, `SampleHeaderIter`, and
  16-bit/24-bit `SamplePcmIter`), proven under `@budget(max_heap_allocs: 0)`.
- Full SF2 §7.3 & §7.9 preset/instrument global + local zone resolver (`SoundFont`,
  `find_preset`, `resolve_zones`) supporting `keyRange`/`velRange` filtering and additive
  preset generator inheritance across all 60 SF2 §8.1.2 generator operators.
- Canonical `.sf2` bank serializer (`Sf2Writer`) verified for round-trip parity and full
  interoperability with `soundfont 0.1.0`.
- 31 unit, property (`std.Tape`), zero-alloc budget, and zero-trap fuzz tests passing on BIR
  VM and native LLVM x86_64 with `0` lint findings and `caps: []`.
