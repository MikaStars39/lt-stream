# lt-stream

Lightweight rateless LT/Fountain block framing and local canvas frame-stream utility written in Go.

## Features

- Rateless systematic + Luby Transform (LT) block encoder with IEEE CRC-32 per-frame verification and SHA-256 integrity metadata
- Optional transparent gzip compression for compressible inputs
- Multi-core parallel frame matrix generation with local HTTP canvas player and terminal fallback
- Zero runtime dependencies (single static binary per platform)

## Quick Start

Download the prebuilt binary for your platform from [Releases](../../releases/latest):

```bash
# Linux x86_64
curl -fSL https://github.com/MikaStars39/lt-stream/releases/latest/download/lt-stream-linux-amd64 -o lt-stream && chmod +x lt-stream
./lt-stream --host 0.0.0.0 --port 8899 --no-open <file>

# macOS Apple Silicon
curl -fSL https://github.com/MikaStars39/lt-stream/releases/latest/download/lt-stream-darwin-arm64 -o lt-stream && chmod +x lt-stream
./lt-stream <file>
```

## CLI Flags

- `--host` — Bind address (default `127.0.0.1`, set `0.0.0.0` for remote access)
- `--port` — HTTP port (default `8899`)
- `--mode` — Layout mode: `dual`, `quad`, `rgb`, `dual-rgb`, `single`
- `--fps` — Target frame rate (default `14`)
- `--block-size` — Payload bytes per block (default `700`)
- `--no-open` — Do not auto-open system browser
- `--terminal` — Render directly in terminal
