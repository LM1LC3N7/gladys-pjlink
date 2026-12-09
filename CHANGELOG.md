# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Trademark notice added: PJLink and its logo (no logo on the cover: JBMIA licenses it to licensees only)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-27

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.1] - 2026-10-26

### Added

- PJLink projectors (class 1 and 2) on the local network, added by IP address
  and created from the Discovery tab: power state, status, input (with the
  input names of class 2), A/V mute, lamp hours and error report.
- Power on, input and A/V mute: decided on the state read just before,
  confirmed by a read back, answered within 3.5 s ("nothing sent", "sent,
  without confirmation", "not applied yet", "refused by the projector").
- Standby, the protective command: first in line, never held back by a
  reading or a command, cancels the commands still waiting, cuts a reading
  frozen for 1 s; never sent again once accepted; not accepted, kept in /data
  and sent again by the readings that show the projector on (3 times at most,
  ERR3 refusals not counted, 2 minutes, with its own power readings every 12 s), decided on a power read
  at a restart.
- Readings always go on: a timer that falls during a background reading
  (follow-up, Check) is set again when that reading ends.
- Optional PJLink password (MD5 digest); a missing or refused password blocks
  its projector without any automatic retry until it is changed or "Check the
  projectors" succeeds.
- Identity checked once per connection (serial number, or maker and model)
  before anything is published or sent.
- "Check the projectors" button; user documentation in English and French.

[Unreleased]: https://github.com/LM1LC3N7/gladys-pjlink/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-pjlink/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-pjlink/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-pjlink/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-pjlink/releases/tag/v0.1.1
