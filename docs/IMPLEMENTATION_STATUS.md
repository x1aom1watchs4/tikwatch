# WristTok implementation status

## Implemented in source
- Xiaomi Vela JS application structure: `src/manifest.json`, `src/app.ux`, and page UX file.
- Round 466 x 466 reference layout.
- Vertical swipe navigation using documented common `touchstart` / `touchend` events.
- Previous/next controls, local like toggle, pause-state UI, and a sample comments panel.
- Three clearly labelled demo feed entries.

## Deliberate limitations
- This is currently a feed UI prototype, not a playable video client. The official Vela documentation located for this implementation documents image/video temporary-file handling through network fetch and audio playback through `@system.audio`, but does not establish a native video playback component/API for the target watch. The screen therefore labels the media surface as not connected rather than pretending that video is playing.
- The sample clips/comments are local demo data, not TikTok content or live comments.
- TikTok's public Display API is not a public For You feed API. No unsupported endpoint or scraped feed is included.
- No RPK has been generated. Xiaomi documents packaging through AIoT-IDE; no verified command-line build pipeline for this exact target was established here.
- No private signing key or certificate is included in the repository.

## Documentation references
- Vela framework and project structure: https://iot.mi.com/vela/quickapp/en/guide/framework/
- Project layout and signing files: https://iot.mi.com/vela/quickapp/en/guide/start/project-overview.html
- Manifest fields and deviceTypeList: https://iot.mi.com/vela/quickapp/en/guide/framework/manifest.html
- AIoT-IDE packaging and debug/release RPK: https://iot.mi.com/vela/quickapp/en/guide/start/use-ide.html
- Common touch/swipe events: https://iot.mi.com/vela/quickapp/en/components/general/events.html
- Network fetch: https://iot.mi.com/vela/quickapp/en/features/network/fetch.html
- Audio API: https://iot.mi.com/vela/quickapp/en/features/other/audio.html
- Scroll component: https://iot.mi.com/vela/quickapp/en/components/container/scroll.html

## Compatibility gate
The 466 x 466 design reference is not proof of target compatibility. Confirm the exact 41 mm watch model's Vela runtime, supported API level, available components, and install path on the physical watch before calling this package compatible.
