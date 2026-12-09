# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Rust library providing async drivers for Waveshare's e-paper displays, built on `embedded-hal-async` and `embedded-graphics`. The library is designed for no_std embedded environments.

## Workspace Structure

- Root workspace with two main components:
  - `epd-waveshare-async/` - Main library crate
  - `samples/` - Sample applications for different microcontrollers (`rp/` for RP2040, `rp2350/` for RP2350, `esp32s3/` for ESP32-S3)

## Core Architecture

The library uses a composable trait-based architecture split into hardware abstraction and functionality traits:

### Hardware Abstraction

- `hw` module traits (`BusyHw`, `DcHw`, `DelayHw`, `ErrorHw`, `ResetHw`, `SpiHw`): Hardware abstraction for SPI communication, GPIO pins (Data/Command, Reset, Busy), and delay timers. Users implement the traits required by their display for their hardware.

### Functionality Traits

The functionality is split into composable traits for granular support and compile-time state checking:

- `Reset`: Basic hardware reset support
- `Sleep`: Displays that can be put to sleep for power saving
- `Wake`: Displays that can be woken from sleep state
- `Clear`: Displays that can be cleared with their base color
- `Displayable`: Base trait for displays that can be updated separately from framebuffer data
- `DisplaySimple`: Basic support for writing and displaying a single framebuffer with configurable bit depth and frame count
- `DisplayPartial`: Support for partial refresh using diff framebuffers against a base framebuffer

The crate provides buffer utilities in the `buffer` module and display-specific modules: `epd2in9`, `epd2in9_v2`, `epd4in2_v2`, `epd7in3e`, and `epd7in5_v2`.

## Common Development Commands

Note that, where possible, any commands in the `samples/rp` directory need to specify the target as `thumbv6m-none-eabi`,
and operate just on code for bins, as standard tests are not available on this target.

### Building and Testing

```bash
# Build the main library
cargo build

# Run tests
cargo test

# Build for release
cargo build --release

# Check without building (including optional logging features)
cargo check && cargo check --features defmt && cargo check --features log && cargo check --package rp-samples --bins --target thumbv6m-none-eabi
```

### Code Quality

```bash
# Format code in the workspace root
cargo fmt && cargo fmt --package rp-samples

# Run clippy linter
cargo clippy && cargo clippy --package rp-samples --bins --target thumbv6m-none-eabi

# Format all files with prettier (via husky)
npx prettier --write --ignore-unknown .
```

### Sample Development (RP2040)

```bash
# Navigate to samples directory
cd samples/rp

# Add required target (if not already added)
rustup target add thumbv6m-none-eabi

# Run a specific sample (requires probe-rs and debug probe)
cargo run --release --bin epd2in9

# List available probes
rs-probe list
```

### Pre-commit Setup

The project uses Husky for pre-commit hooks:

```bash
# Install dependencies (if not done)
npm ci

# Husky is automatically set up via package.json prepare script
```

## Dependencies and Features

The library supports optional logging via:

- `defmt` feature for embedded logging
- `log` feature for standard Rust logging

Key dependencies:

- `embedded-hal-async` and `embedded-hal` for hardware abstraction
- `embedded-graphics` for drawing operations
- Embassy framework for async embedded development (dev dependencies)

## Testing

Tests are run with standard `cargo test`. The samples act as integration tests and require actual hardware (RP2040 with debug probe) to run.

## Display Support

Currently supports:

- 2.9" EPD v1 (`epd2in9` module, RP2040 sample in `samples/rp/src/bin/epd2in9.rs`)
- 2.9" EPD v2 (`epd2in9_v2` module, RP2040 sample in `samples/rp/src/bin/epd2in9_v2.rs`)
- 4.2" EPD v2 (`epd4in2_v2` module, RP2040 sample in `samples/rp/src/bin/epd4in2_v2.rs`)
- 7.3" Spectra 6 EPD (`epd7in3e` module, ESP32-S3 sample in `samples/esp32s3/src/bin/epd7in3e.rs`)
- 7.5" EPD v2 (`epd7in5_v2` module, RP2350 sample in `samples/rp2350/src/bin/epd7in5_v2.rs`)

Each display driver should have corresponding sample code in the `samples/` directory.
