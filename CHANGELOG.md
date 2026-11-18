# Changelog

## 1.0.6-beta.1

- Added this changelog to document the beta release series.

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
