# Menyoo DX12 4.3.2 — LMB 0.9.1 + Water -500 m

This repository contains the reproducible Windows x64 build recipe and water-depth patch for the Menyoo DX12 4.3.2 customization.

## Included changes
- Integrates the upstream Larp More Better 0.9+ host-runtime input/controller fix from [PR #254](https://github.com/joeplenty/menyoo-dx12/pull/254), using its reviewed head branch `UnknownSafe/menyoo-dx12:host-runtime-input`.
- Extends the sea-level lower bound to -500 m and adds the **Remove All Water (-500 m)** preset while retaining **Drain Ocean (-50 m)**.
- Builds all Windows x64 install modes and packages them into a downloadable GitHub Actions artifact.

## Build
Pushes to `main` and manual `workflow_dispatch` both run `.github/workflows/build-windows.yml`. The workflow checks out the upstream 4.3.2 source at the controller-fix branch, applies `patches/water-500.patch`, runs the workspace tests, and packages the release ZIPs.

The upstream Rust source is fetched at build time rather than duplicated in this repository. The patch and build recipe are versioned here so the customized build is reproducible.

## Install
Download the `Menyoo-DX12-...` ZIP from the successful workflow run's **Artifacts** section, extract it, and run `Install-Menyoo.cmd`. Back up your existing Menyoo folder first.
