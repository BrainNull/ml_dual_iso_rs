# ml_dual_iso_rs

This fork of [Tinnci/ml_dual_iso_rs](https://github.com/Tinnci/ml_dual_iso_rs) converts Magic Lantern Dual ISO CR2 files to 16-bit DNG. The command-line tool uses Rust and rawler to decode the input and write the result.

## Changes in this fork

- Fix the RAW to EV conversion and its inverse across the 16-bit range. [Upstream PR #9](https://github.com/Tinnci/ml_dual_iso_rs/pull/9) covers just this fix and its regression test.
- Compare matching colour rows and estimate a separate black level for each row phase and column parity when the sensor has a usable masked border.
- Keep measured samples in their original positions. Estimate missing samples from the same colour, then blend the exposures in linear low-ISO units.
- Use the camera colour profile and write the estimated white balance, capture metadata, orientation and a thumbnail to the DNG.
- Process rows in parallel and handle input files one at a time to limit peak memory use.

## Quick start

Use a current stable Rust toolchain. Work on local copies of your CR2 files. The converter writes the DNG next to the input.

```bash
git clone https://github.com/BrainNull/ml_dual_iso_rs.git
cd ml_dual_iso_rs
cargo build --release -p cr2hdr
cargo test --release -p dual-iso-core
cargo run --release -p cr2hdr -- --skip-existing IMG_0001.CR2 IMG_0002.CR2
cargo run --release -p cr2hdr -- --compress lossless IMG_0003.CR2
```

The CLI skips frames with no detected Dual ISO pattern. It refuses to overwrite an existing DNG. Use `--skip-existing` to skip existing outputs without reporting an error.

## Validation and limits

The Windows CLI was tested on a single Canon EOS M set. It produced 36 DNG files and skipped 23 ordinary CR2 files, matching the original cr2hdr classification. All 36 DNG files decoded with LibRaw through rawpy and retained the capture date and orientation. One lossless output was also checked for pixel equality with the uncompressed output.

The edge interpolation differs from the original C implementation. Colour and brightness can differ in low light. Other camera models, DNG input, the GUI and compatibility with individual photo editors still need testing. Some inherited CLI flags are experimental.

## Workspace Layout

```
ml_dual_iso_rs/
├── Cargo.toml               # workspace root (resolver v3, edition 2024)
├── xtask/                   # task runner  (cargo xtask <task>)
├── crates/
│   ├── dual-iso-core/       # core library – pipeline algorithms
│   └── dual-iso-gui/        # egui/eframe desktop GUI
└── bins/
    └── cr2hdr/              # CLI binary (clap)
```

---

## xtask Tasks

| Command | Description |
|---|---|
| `cargo xtask check` | `fmt --check` + `clippy -D warnings` |
| `cargo xtask fmt` | Auto-format all crates |
| `cargo xtask test` | Run all unit tests |
| `cargo xtask dist` | Release build → `dist/` folder |
| `cargo xtask run-cli [-- ARGS]` | Build & run `cr2hdr` CLI, pass extra args after `--` |
| `cargo xtask run-gui` | Build & run the GUI application |

---

## Credits

Original C implementation by **a1ex** and contributors: [Magic Lantern dual_iso module](https://bitbucket.org/hudson/magic-lantern/).

AMaZE algorithm from **RawTherapee**.

Kelvin→RGB conversion from CIE daylight locus formulae.

---

## License

Licensed under the **GNU General Public License v2.0** – see [LICENSE](LICENSE).
