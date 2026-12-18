# WristTok: platform research and compatibility gate

Research date: 2026-12-18

## 1. Target device: Xiaomi Watch S4 41 mm

Xiaomi's official 41 mm specification page lists:
- 1.32-inch AMOLED
- 466 × 466 pixels
- Bluetooth 5.4
- Xiaomi HyperOS 3

Source: https://www.mi.com/global/product/xiaomi-watch-s4-41mm/specs/

Xiaomi's regional Watch S4 41 mm FAQ says the watch is paired with Mi Fitness. The official general Watch S4 FAQ explicitly lists third-party apps as "Not supported":
https://www.mi.com/uk/support/faq/details/KA-517264/

The exact public evidence currently does **not** establish third-party app installation for the 41 mm model.

## 2. Xiaomi Vela and RPK

Xiaomi's Vela JS application documentation defines a JS application structure based on `manifest.json`, `.ux` pages and resources:
https://iot.mi.com/vela/quickapp/en/tools/

The Vela package format is `.rpk`. Xiaomi documents debug packaging and release packaging in AIoT-IDE:
https://iot.mi.com/vela/quickapp/en/tools/release/start.html
https://iot.mi.com/vela/quickapp/en/tools/start/use-ide.html

The Vela project overview documents the `sign/` directory with `certificate.pem` and `private.pem`:
https://iot.mi.com/vela/quickapp/en/guide/start/project-overview.html

The official signing instructions describe generating a key and certificate using OpenSSL and using AIoT-IDE's Publish workflow. The Vela FAQ says the same certificate must be retained for app/phone interconnection; changing it can prevent an app from being listed:
https://iot.mi.com/vela/quickapp/en/guide/other/faq.html

**Important distinction:** a valid Vela RPK is not proof that a particular Xiaomi watch model permits installing or running it.

## 3. Vela Watch S4 target is not proven to be the 41 mm watch

Xiaomi's Vela multi-screen table lists "Xiaomi Watch S4" as a 1.43-inch, 466×466 Vela target:
https://iot.mi.com/vela/quickapp/en/guide/multi-screens/

The official 41 mm product specification says 1.32-inch, 466×466. The screen resolution happens to match, but the physical display size differs. The Vela documentation does not identify this 1.43-inch target as "Watch S4 41 mm".

Xiaomi's Vela real-device debugging documentation says Watch S4 real-device debugging requires a special firmware/OTA path and is currently open only to specific partners:
https://iot.mi.com/vela/quickapp/en/tools/devicedebug/start.html

This is not a public installation guarantee for the 41 mm model.

## 4. Network and media capabilities found in Vela docs

Vela documents `@system.fetch` for HTTP requests and lists Xiaomi Watch S4 (without a 41 mm qualifier) in its support table:
https://iot.mi.com/vela/quickapp/en/features/network/fetch.html

Vela documents `@system.request` for file downloads:
https://iot.mi.com/vela/quickapp/en/features/network/request.html

The documented media API found in the public interface catalogue is `@system.audio`, with play/pause/stop and audio playback state. It is an audio API, not a documented video decoder or video surface:
https://iot.mi.com/vela/quickapp/en/features/other/audio.html

The public docs reviewed here do not establish:
- a supported video playback component/API for the 41 mm model;
- hardware video decoder availability, codecs, or limits;
- direct HTTPS video stream playback on the 41 mm;
- an embedded web player/browser component available to third-party apps on the 41 mm.

Absence from the reviewed docs is not proof that no private partner API exists. It means we cannot responsibly implement against one without Xiaomi's matching SDK documentation and a real-device test.

## 5. TikTok official API constraints

TikTok Display API requires a TikTok developer account, product approval, user authorization, and scopes such as `user.info.basic` and `video.list`. It returns metadata and an `embed_link`; the documented use is to show the authorized user's videos through TikTok's embedded experience. It does not document a general public "For You" feed or raw downloadable MP4 URLs:
https://developers.tiktok.com/docs/en/display-api-get-started
https://developers.tiktok.com/docs/en/display-api-overview

The comments endpoint found in TikTok documentation belongs to the Research API and requires the `research.data.basic` scope:
https://developers.tiktok.com/docs/en/research-api-specs-query-video-comments

That is not a general consumer comments API. Eligibility and access approval are separate requirements. No account tokens or private endpoints will be used.

## 6. Consequences for WristTok

At present, a faithful TikTok-like feed with direct on-watch video and comments cannot be claimed as implementable on Xiaomi Watch S4 41 mm from public, verified APIs.

A future fallback could be a companion-phone architecture: the phone obtains authorized media metadata and transfers small, explicitly supported assets to the watch. But that still requires confirmation that the 41 mm firmware accepts a watch app and exposes the required inter-device APIs. It does not solve native video playback until a supported video renderer/decoder is confirmed.

## 7. Required evidence before code/build

1. Xiaomi confirmation that the exact Watch S4 41 mm SKU/firmware supports third-party Vela RPK installation.
2. Matching AIoT-IDE/runtime/device SDK and target profile for the 41 mm device.
3. Public or partner-approved video rendering API documentation, including supported codecs, resolution, stream/file support, memory limits, and lifecycle cleanup.
4. Supported install route for this exact model (not instructions for another Watch S4 variant).
5. Successful on-device test of a tiny signed sample RPK before implementing the feed.
6. Reproducible command-line packaging/signing method suitable for GitHub Actions, or an official supported CI image/toolchain.

Until those gates pass, do not produce or label any artifact as a compatible release RPK.
