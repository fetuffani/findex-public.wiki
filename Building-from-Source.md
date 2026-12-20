# Building from source

The toolchain is pinned in `rust-toolchain.toml` (Rust edition 2024).

## With Docker (recommended, nothing installed on the host)

```sh
scripts/dev.sh image                       # build the toolchain image once
scripts/dev.sh cargo build --release       # binaries in the findex-target volume
scripts/dev.sh cargo test --workspace      # all tests
scripts/dev.sh cargo bench -p findex-core  # search benchmark (FINDEX_BENCH_ENTRIES, default 1M)
scripts/screenshots.sh                     # GUI screenshots under Xvfb → docs/screenshots/
scripts/dev.sh clean                       # remove the cache volumes
```

The cargo registry and `target/` live in Docker volumes; only the source tree is on the host.

## Natively

Linux needs the GUI development packages:

```sh
sudo apt-get install libfontconfig1-dev libfreetype6-dev libxkbcommon-dev libwayland-dev \
  libx11-dev libxcursor-dev libxrandr-dev libxi-dev libxcb1-dev
cargo build --release
```

On Windows, the MSVC build tools are enough: `cargo build --release`.

## Before sending a change

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

CI runs the same on Linux and Windows. Content-extraction tests need `FINDEX_EXTRACT_EXE` pointing at
a built `findex-extract`.

## Translations

User-visible text lives in Fluent catalogs, `crates/findex-i18n/locales/<lang>/findex.ftl`. English
(`en-US`) is the reference, and a test fails if another catalog is missing a key. To add a language,
copy the `en-US` folder, translate it, and register the locale in `findex-i18n`.

## Releases

Pushing a tag `vX.Y.Z` builds release archives for Linux and Windows (x64 and ARM64) with SHA-256 checksums
and publishes them on the Releases page, where the auto-updater finds them.
