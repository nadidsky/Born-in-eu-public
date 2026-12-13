> **Moved:** new releases are published at https://github.com/wombatsoft81/Born-in-EU. Installed apps move there by themselves with their next update; this repository gets one last release and then stops.

# Born in EU

An Android app that tells you where a brand really comes from and suggests European alternatives. This repository
only publishes the app's signed releases and its signed brand data; the source code is not here.

## Install

- Download the APK from the [latest release](https://github.com/nadidsky/Born-in-eu-public/releases/latest) and open
  it on your phone, or
- follow this repository in [Obtainium](https://github.com/ImranR98/Obtainium) to get updates automatically.

Installed apps also check this repository for app and brand data updates by themselves.

## Brand data

`feed/` holds the current brand data: `manifest.json`, its signature `manifest.json.sig`, and the `brands-*.dat` file it
names. The app accepts the data only when the signature checks out.

The brand data is licensed under **CC BY-NC-SA 4.0** (credit Born in EU, non-commercial, share alike); see
[DATA-LICENSE.md](DATA-LICENSE.md) for details and the third-party parts.

## Signature

Every release is signed with the same key. SHA-256 of the signing certificate:

`32ed83f810f1986e265eeca2e998dba245e6de396d72ae8fee694818fd5e078d`

The app refuses an update signed with any other key.