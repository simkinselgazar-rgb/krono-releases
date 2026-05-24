# Krono Releases

Public mirror of Krono release artifacts. The application source code lives in the private
[simkinselgazar-rgb/on-device-scribe](https://github.com/simkinselgazar-rgb/on-device-scribe)
repo; this repo exists so the in-app auto-updater can fetch a publicly-cacheable update
manifest (`latest.json`) and the signed `Krono.app.tar.gz` it points at.

## Install

Grab the latest `.dmg` from the [Releases](https://github.com/simkinselgazar-rgb/krono-releases/releases) tab.

## Verify

Every binary is:
- Code-signed with Developer ID Application: Ahmed Elgazar (Team ID 3BB4JMG8GR)
- Apple-notarized and stapled
- The updater `.tar.gz` is also ed25519-signed (the public key is embedded in the app)

## License

The Krono application is proprietary. The open-source core it builds on is
[scribe-engine](https://github.com/simkinselgazar-rgb/scribe-engine), Apache-2.0.
