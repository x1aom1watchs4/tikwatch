# WristTok

WristTok is a Xiaomi Vela JS application prototype with a 466 × 466 round-watch feed UI.

## Implemented

- Vela project structure and manifest
- Swipe-based demo feed navigation
- Like toggle, pause-state control, and sample comments panel
- GitHub Actions source validation (manifest JSON and required UX files)

See [docs/IMPLEMENTATION_STATUS.md](docs/IMPLEMENTATION_STATUS.md) for what works and what is deliberately not claimed.

## Important compatibility and media limits

This repository does **not** yet claim to be an installable or tested application for Xiaomi Watch S4 41 mm. Xiaomi's public Vela documentation has device support information for a product called "Xiaomi Watch S4", but the 41 mm model must not be assumed equivalent to that Vela target without model-specific confirmation.

The current media surface is a labelled placeholder. It does not play video. The official Vela pages consulted document network fetch (including temporary file URIs) and audio playback, but do not establish a video playback component/API for this target model.

No RPK has been generated, no signing key is committed, and the GitHub Actions workflow validates source only. It does not compile or sign an RPK.

## Documentation

- [Research and compatibility evidence](docs/RESEARCH.md)
- [Implementation status and known limitations](docs/IMPLEMENTATION_STATUS.md)
