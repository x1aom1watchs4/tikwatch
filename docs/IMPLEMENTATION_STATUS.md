# WristTok implementation status

## Implemented in source
- Xiaomi Vela JS application structure: `src/manifest.json`, `src/app.ux`, and page UX file.
- Round 466 x 466 reference layout.
- Vertical swipe navigation using documented common `touchstart` / `touchend` events.
- Previous/next controls, local like toggle, pause-state UI, and a sample comments panel.
- Three clearly labelled demo feed entries.
- Pinned `aiot-toolkit@2.0.5` dependency and npm scripts for `aiot build` / `aiot release`.
- GitHub Actions workflow `.github/workflows/release-rpk.yml` that creates Vela signing files from repository secrets, runs the official `aiot release` command, checks for an RPK output, and uploads it as a workflow artifact.
- `.gitignore` excludes `sign/`, generated build folders, and RPK files.

## Configure signing secrets
In the GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret** and add these two secrets:

- `VELA_PRIVATE_PEM`: the complete text contents of `sign/private.pem`.
- `VELA_CERTIFICATE_PEM`: the complete text contents of `sign/certificate.pem`.

Create the pair using AIoT-IDE's Publish/signature flow or the OpenSSL command in Xiaomi's official Vela documentation. Keep the same pair for future releases. Never commit either PEM file and never paste the private key into chat.

After both secrets are saved, push to `main` or run **Actions → Build signed WristTok RPK → Run workflow**. Download the `WristTok-release-rpk` artifact from the completed workflow run. The workflow currently runs `npm install` and `npm run release` using `aiot-toolkit@2.0.5`.

## Deliberate limitations
- The workflow is committed but has not yet been executed in GitHub Actions. Therefore no signed RPK artifact has been generated or verified yet.
- This is currently a feed UI prototype, not a playable video client. The official Vela documentation located for this implementation documents network fetch and audio playback through `@system.audio`, but does not establish a native video playback component/API for the target watch.
- The sample clips/comments are local demo data, not TikTok content or live comments.
- TikTok's public Display API is not a public For You feed API. No unsupported endpoint or scraped feed is included.
- No private signing key or certificate is included in the repository.

## Documentation references
- Vela framework and project structure: https://iot.mi.com/vela/quickapp/en/guide/framework/
- Project layout and signing files: https://iot.mi.com/vela/quickapp/en/guide/start/project-overview.html
- Manifest fields and deviceTypeList: https://iot.mi.com/vela/quickapp/en/guide/framework/manifest.html
- AIoT-IDE packaging and debug/release RPK: https://iot.mi.com/vela/quickapp/en/guide/start/use-ide.html
- AIoT-toolkit CLI build and release commands: https://iot.mi.com/vela/quickapp/en/tools/toolkit/start.html
- Release packaging: https://iot.mi.com/vela/quickapp/en/tools/release/release.html
- Signing FAQ and certificate persistence: https://iot.mi.com/vela/quickapp/en/guide/other/faq.html
- Common touch/swipe events: https://iot.mi.com/vela/quickapp/en/components/general/events.html
- Network fetch: https://iot.mi.com/vela/quickapp/en/features/network/fetch.html
- Audio API: https://iot.mi.com/vela/quickapp/en/features/other/audio.html

## Compatibility gate
The 466 x 466 design reference is not proof of target compatibility. Confirm the exact 41 mm watch model's Vela runtime, supported API level, available components, and install path on the physical watch before calling this package compatible.
