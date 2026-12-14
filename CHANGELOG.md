# Changelog

## 1.0.6-beta.1

### Changed

- Upgraded Sinric Pro to 6.1.0, which handles relative volume adjustments and absolute volume reporting without the local patch.
- Removed the Sinric Pro 5.1.0 patch and the `patch-package` install hook.
- Report the Yamaha receiver's adjusted volume as a 0–100% absolute level after Alexa relative volume commands.

## 1.0.6-beta.0

### Added

- Optional HTTP Basic Authentication for the dashboard and its API routes.
- A five-second inactivity timeout and HTTP status handling for Yamaha API requests.
- Shared HomeKit and dashboard access to the Yamaha controller, with simultaneous status requests coalesced.
- Shutdown cleanup for HomeKit polling and the Sinric Pro connection.
- Homebridge UI schema fields for input mappings and optional dashboard credentials.
- Automated checks for Yamaha request behavior and dashboard authentication.

### Documentation

- Expanded setup, configuration, Alexa command, input mapping, volume, compatibility, security, and troubleshooting guidance.
- Restored npm-compatible architecture and dashboard image embeds linked to `docs/architecture.png` and `docs/dashboard.png`.
