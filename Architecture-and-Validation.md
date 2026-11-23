# SonoWing — Architecture, Modules & Validation

**Version**: `1.1.0`  
**Repository**: `crvscience-sonowing`

## Source Modules (`src/`)
- `src/call_extractor.rs`
- `src/dsp.rs`
- `src/exporters.rs`
- `src/gui.rs`
- `src/harmonic_tracker.rs`
- `src/lib.rs`
- `src/live_mic.rs`
- `src/main.rs`
- `src/mfcc_cluster.rs`
- `src/soundscape_indices.rs`
- `src/storage.rs`
- `src/synth_presets.rs`
- `src/taxa_library.rs`
- `src/ultrasonic_audio.rs`
- `src/wav_guano.rs`

## Test Suites (`tests/`)
- `tests/bioacoustic_suite.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/sonowing-bioacoustic-echolocation-analyzer.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
