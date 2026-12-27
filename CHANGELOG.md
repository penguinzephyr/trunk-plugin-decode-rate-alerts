# Changelog

## [0.2.2]

- Updated to plugin SDK 0.27.0 for Trunk Recorder Pro 0.8.6. This release requires plugin API 2. Keep v0.2.1 on API 1 recorders. The plugin settings and alert behaviour are unchanged.

## [0.2.1]

- Updated to Trunk Recorder Pro plugin SDK 0.23.0.
- Sites with identical names now have independent alert timers when the recorder supplies stable system and site IDs. Notification text and existing settings stay the same.
- Added regression tests for alert timing, duplicate suppression and recovery.
