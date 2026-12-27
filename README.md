# Dairy Hub Updates

This repository hosts public Windows desktop release artifacts and auto-update metadata for Dairy Hub.

It contains release downloads only. Application source code, environment files, credentials, backend configuration, and cooperative data do not belong here.

Each stable release is expected to include:

- `Dairy-Hub-Setup-<version>-x64.exe`
- `Dairy-Hub-Setup-<version>-x64.exe.blockmap`
- `latest.yml`

Dairy Hub desktop clients use this repository as their public `electron-updater` GitHub release feed. Access to cooperative data remains controlled by the Dairy Hub backend and its normal authentication and authorization checks.
