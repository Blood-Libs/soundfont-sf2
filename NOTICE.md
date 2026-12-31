# Third-Party Notices & Attribution

`soundfont_sf2` (`Blood-Libs/soundfont-sf2`) is an independent, clean-room implementation
written in pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, zero external dependencies).

## Reference Implementations & Specifications Studied

1. **OxiSynth / `soundfont` (`0.1.0`)**
   - Repository: `https://github.com/PolyMeilex/OxiSynth`
   - Commit studied: `151b2be8dfcbe9b223d3454f172ffbbc22858808` (and published `soundfont 0.1.0` crate)
   - License: MIT
   - Copyright: OxiSynth / PolyMeilex contributors
2. **SoundFont Technical Specification 2.01 & 2.04**
   - Creative Labs / E-mu Systems RIFF `sfbk` specification (`INFO`, `sdta`, `pdta` Hydra chunks,
     generator operators §8.1.2, modulator encoding §8.2, and zone inheritance §7.3/§7.9).

No source code was copied verbatim from the reference repository; all Blood modules,
zero-allocation iterators, zone resolution, and canonical `.sf2` writers were authored from
scratch for Blood `v0.0.26`.
