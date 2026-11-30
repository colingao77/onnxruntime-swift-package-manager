# Mirror of microsoft/onnxruntime-swift-package-manager

This repository is a verbatim mirror of `https://github.com/microsoft/onnxruntime-swift-package-manager`,
which disappeared from GitHub around 2026-11-17. Its binary host `download.onnxruntime.ai` stopped
serving valid TLS at the same time. Upstream code is MIT licensed (see `LICENSE`).

## What differs from upstream

Exactly one commit on top of upstream commit `b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2` (upstream tag `1.24.2`).
It changes only the two `url:` values in `Package.swift` so the binary targets download from this
repository's GitHub Release `1.24.2` instead of `download.onnxruntime.ai`. The `checksum:` values are
unchanged. Verify with:

    git diff b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2 1.24.2 -- Package.swift

## Binary assets

The zips attached to release `1.24.2` are the original files served by Microsoft, taken from a
SwiftPM artifact cache populated on 2026-03-05. Their SHA-256 match the checksums upstream published
in `Package.swift`, which SwiftPM re-verifies on every download:

    f7100a992d2a8135168c8afd831e6a58b465349101982aa58b3e11d36e600b54  pod-archive-onnxruntime-c-1.24.2.zip
    346522d1171d4c99cb0908fa8e4e9330a4a6aad39cd83ce36eb654437b33e6b5  pod-archive-onnxruntime-extensions-c-0.13.0.zip

## Usage

    .package(url: "https://github.com/colingao77/onnxruntime-swift-package-manager", exact: "1.24.2")

Only version 1.24.2 is provided. This mirror will not track newer upstream releases.
