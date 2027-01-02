# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- pydroplet requirement raised to `~=2.5.0`, the version Home Assistant core pins
  from 2026.10 on (Hassfest rejects a requirement that conflicts with core's pin).
  2.5.0 also brings longer connection timeouts and properly closed connections.
- The config flow now closes the validation connection after checking the pairing
  code, as the core integration does
- **Minimum Home Assistant version raised to 2026.11.0** (was 2026.8.0): releases
  before 2026.10 pin pydroplet 2.4.0 in core, which conflicts with this
  integration's requirement, and the integration now uses APIs introduced in
  2026.11. The Marketplace will not offer this update to older cores.
- **Water-leak repair issue per device** - each Droplet now has its own leak
  issue, linked to its integration entry (shown on the entry's page, removed
  with it). Before, two devices shared one issue. An active leak also shows its
  repair again after a Home Assistant restart.
- **Marketplace category and quality tier** - the manifest declares the
  `water.meters_leak_detection` category and the Gold quality scale tier.
- **Validation engine** - forms use probatio, Home Assistant's validation engine,
  instead of voluptuous. No user-visible change.
- **Development tooling** - tests run on `pytest-homeassistant` 2026.11.0, the
  test package published by Home Assistant core.
- **Marketplace connectivity filter** - the manifest declares `network`.

### Fixed

- Running the core Droplet integration alongside Droplet Plus no longer
  double-counts Droplet Plus consumption: pydroplet 2.4.1+ keeps volume
  accumulators per instance (Hydrific/pydroplet#7). This closes the Known Issue
  listed under 1.0.1 and 1.0.2 (core runs pydroplet 2.5.0 as well from 2026.10
  on, below the new minimum version)

## [1.0.2] - 2026-10-04

### Changed

- Water tariff is no longer limited to 0.01 steps, so low per-gallon rates
  such as $0.0055/gal can be entered: setup and options accept any
  precision, and the Water tariff entity uses 0.0001 steps (Refs #20)
- Minimum Home Assistant version raised to 2026.8.0 (was 2026.3.0)
- README: how to set up tiered water tariffs with a Utility Meter and a
  template sensor (Refs #20)

### Known Issues

- Running the core Droplet integration alongside Droplet Plus still
  double-counts Droplet Plus consumption. pydroplet 2.4.1 fixes the shared
  state (Hydrific/pydroplet#7), but Home Assistant core still pins pydroplet
  2.4.0, so Droplet Plus cannot require 2.4.1 yet. Run only one of the two
  integrations until core updates its pin.

## [1.0.1] - 2026-08-17

### Fixed

- Consumption totals no longer double on integration reload (e.g. after
  changing options): stale pydroplet accumulators from a previous setup are
  now removed before registering fresh ones, and deregistered on shutdown
  (Refs #12)

### Known Issues

- Running the core Droplet integration alongside Droplet Plus still
  double-counts Droplet Plus consumption due to shared state in the pydroplet
  library (reported upstream: Hydrific/pydroplet#7). Run only one of the two
  integrations until a fixed pydroplet release ships.

## [1.0.0] - 2026-08-16

First stable release of the Droplet Plus integration.

### Changed

- Minimum supported Home Assistant version raised to 2026.3.0 (Python 3.14 baseline)
- pydroplet requirement bumped to `~=2.4.0`

### Fixed

- Flow rate sensors now default to gal/min on imperial (US customary) installs,
  matching the volume sensors shown in gallons (Reported in #12)

### Quality

- Test coverage raised to 100% (113 tests)
- Type checking (ty) added to the lint pipeline

## [0.1.0-beta.1] - 2026-02-22

First beta release of the Droplet Plus integration.

### Added

- Full Droplet integration with pydroplet accumulators
- Automatic device discovery via Zeroconf
- Real-time water flow rate and volume monitoring
- Consumption tracking (hourly, daily, weekly, monthly, yearly, lifetime)
- Water cost estimation with configurable tariff
- Flow statistics (averages, peaks, minimums over various periods)
- Leak detection with configurable threshold
- Device triggers for leak events
- Diagnostics support
- Config flow with manual and Zeroconf setup
- Options flow for tariff and leak threshold configuration

[Unreleased]: https://github.com/alexdelprete/ha-droplet-plus/compare/v1.0.2...HEAD
[1.0.2]: https://github.com/alexdelprete/ha-droplet-plus/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/alexdelprete/ha-droplet-plus/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/alexdelprete/ha-droplet-plus/compare/v0.1.0-beta.1...v1.0.0
[0.1.0-beta.1]: https://github.com/alexdelprete/ha-droplet-plus/releases/tag/v0.1.0-beta.1
