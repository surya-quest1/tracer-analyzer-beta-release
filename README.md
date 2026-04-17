# Shinro Analyzer (macOS ARM64)

## Prerequisites

- Apple Silicon (M1/M2/M3) Mac
- Terminal

## Install

Download and extract the release:

```bash
curl -L -o shinro-analyzer-macos-arm64.zip https://github.com/surya-quest1/tracer-analyzer-beta-release/releases/download/v1.0.0-beta/shinro-analyzer-macos-arm64.zip && unzip shinro-analyzer-macos-arm64.zip && rm shinro-analyzer-macos-arm64.zip
```

## Permissions & Security

macOS quarantines downloaded executables. Binary needs execute permission too. Fix both:

```bash
# Grant execute permission
chmod +x shinro-analyzer-macos-arm64

# Remove quarantine flag
xattr -d com.apple.quarantine shinro-analyzer-macos-arm64
```

## Run

```bash
./shinro-analyzer-macos-arm64
```

Binds to port `3000`. On init, opens `http://localhost:3000` in default browser.
