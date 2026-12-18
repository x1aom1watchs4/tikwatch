# WristTok

WristTok is a research-stage project targeting **Xiaomi Watch S4 41 mm**.

## Compatibility gate

A sideloadable RPK has **not** been established for the 41 mm model. Xiaomi's public Vela documentation describes RPK packaging and lists a device called "Xiaomi Watch S4", but its screen table identifies that Vela target as a 1.43-inch, 466×466 device. Xiaomi's official Watch S4 41 mm specification identifies a 1.32-inch, 466×466 display and HyperOS 3. Xiaomi's Watch S4 FAQ also says third-party apps are not supported.

These are materially different facts; support for the Vela "Watch S4" target must not be assumed to include the 41 mm model.

**Therefore this repository does not currently claim to build an installable WristTok RPK for Watch S4 41 mm.** No APK or renamed ZIP will be presented as an RPK.

## Research

See [docs/RESEARCH.md](docs/RESEARCH.md) for primary-source findings, known blockers, and the evidence required before implementation.

## Current status

- [x] Confirm official 41 mm display and OS specification
- [x] Identify Xiaomi Vela RPK packaging/signing documentation
- [x] Identify official third-party-app limitation in Xiaomi's Watch S4 FAQ
- [x] Identify the difference between the Vela Watch S4 target and the 41 mm model
- [ ] Obtain Xiaomi confirmation that Watch S4 41 mm accepts third-party Vela RPK apps
- [ ] Obtain the matching device SDK/runtime and supported media API documentation
- [ ] Verify installation and playback on the actual 41 mm watch
- [ ] Implement and enable a release workflow only after the above gates pass

## Why no fake build workflow?

The public documentation describes packaging in AIoT-IDE, but does not establish a supported, reproducible headless GitHub Actions toolchain for the 41 mm watch. CI must not produce an artifact labelled "compatible RPK" until that toolchain and target compatibility are proven.
