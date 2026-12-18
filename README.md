# WristTok

WristTok is a Xiaomi Vela JS application prototype with a 466 × 466 round-watch feed UI.

## Implemented

- Vela project structure and manifest
- Swipe-based demo feed navigation
- Like toggle, pause-state control, and sample comments panel
- Pinned `aiot-toolkit@2.0.5` CLI dependency
- GitHub Actions workflow for signed production RPK builds

## Enable signed RPK builds

1. Generate a signing pair in AIoT-IDE (Publish/signature flow), or use the OpenSSL command documented by Xiaomi.
2. In GitHub, open **Settings → Secrets and variables → Actions**.
3. Create repository secrets named `VELA_PRIVATE_PEM` and `VELA_CERTIFICATE_PEM`. Paste the full contents of the corresponding PEM files into each secret.
4. Push to `main`, or manually run **Actions → Build signed WristTok RPK → Run workflow**.
5. Download the `WristTok-release-rpk` artifact from the completed workflow run.

**Never commit the PEM files or paste the private key into chat.** The workflow materializes them only on the runner and removes the `sign/` directory after the build.

## Important compatibility and media limits

This repository does **not** yet claim to be an installable or tested application for Xiaomi Watch S4 41 mm. Xiaomi's public Vela documentation has device support information for a product called "Xiaomi Watch S4", but the 41 mm model must not be assumed equivalent to that Vela target without model-specific confirmation.

The current media surface is a labelled placeholder. It does not play video. The official Vela pages consulted document network fetch (including temporary file URIs) and audio playback, but do not establish a video playback component/API for this target model.

The signed release workflow has been committed but has not yet been run successfully. No signed RPK artifact is currently available. GitHub Actions source validation is separate from the actual release build.

## Documentation

- [Research and compatibility evidence](docs/RESEARCH.md)
- [Implementation status and signing setup](docs/IMPLEMENTATION_STATUS.md)
