# boustro Native

A programmable grid sequencer for macOS built with C++17, iPlug2, Metal and SuperCollider. Route playheads through editable cells, set independent clocks for grid regions and launch scenes on a shared beat.

[Download boustro Native v0.3.1](https://github.com/maetyu-d/boustro_native/releases/tag/v0.3.1) for Apple Silicon and macOS 12 or later. Unzip it and drag **boustro Native.app** to Applications. This native release is ad-hoc signed and has no Apple notarization. The C++ engine and Metal views run with a bundled SuperCollider server. See the [native guide](iplug/README.md) for keyboard shortcuts, projects and recovery limitations.

## Source and examples

The [native implementation](iplug/) includes the standalone app, build scripts and regression tests. Start with the [native guide](iplug/README.md) or try [Crosscurrents](iplug/demos/README.md) in **Examples → Live performance**.

The [language reference](LANGUAGE.md) and [examples](examples/) are shared with the [original boustro application](https://github.com/maetyu-d/boustro). This repository retains the Python reference engine for build tooling and parity tests.
