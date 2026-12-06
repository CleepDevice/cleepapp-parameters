# Changelog

## [3.0.0] - 2026-12-06

### Changed

- Replace `postinst.sh` with declarative `scripts/postinst.json`
- Migrate tests to fit core changes
- Use config-tabs from Cleep design system
- Raise backend unit-test coverage to 100% (auth publish/reload, timezone success path, configure/on_stop, sun/country edge cases)
- Bump prebuilt wheels to numpy 2.0.2 and scipy 1.13.1 (Python 3.9 / bullseye armv7l)
- Add black/isort pre-commit hooks (same setup as cleepapp-update)

### Added

- Emit propagated `parameters.auth.update` when HTTP auth is enabled/disabled so peers refresh the lock icon without reconnecting
- Publish effective auth status to inventory so cleepbus can advertise it to peers

### Fixed

- Pin `pycountry-convert==0.7.2` in `postinst.json` (range with `<`/`>` breaks shell-based pip)
- Map tiles fill the panel again when Localisation is opened from config-tabs (Leaflet `invalidateSize`)
- Revert secured-access switch when enable/disable RPC fails
- Accept integer latitude/longitude in `set_position` (JSON clients)
- Clear stale sunrise/sunset values when position is unset
- Ignore `__pycache__` / `.pytest_cache` in git
- Align hostname help text with backend rules; fix auth/map copy typos
- Allow map coordinates at 0°; wire config-map disabled binding

## [2.3.2] - 2024-11-11

### Fixed

- Install newer numpy version v1.26.4
- Install newer scipy version v1.13.1

## [2.3.1] - 2024-11-08

### Fixed

- Install system dependencies in Cleep

## [2.3.0] - 2024-09-30

### Added

- Handle secured access (aka auth)

### Changed

- Use TaskFactory

### Fixed

- Fix documentation
- Fix numpy install

### Updated

- Use cleep config components

## [2.2.0] - 2023-03-10

### Changed

- Clean code
- Update code after core changes (profiles)

### Added

- Add function to return current time data

## [2.1.1] - 2022-02-01

### Fixed

- Fix bug detected after new year
- Fix unit test issue with time lib mock
- Format files with black

## [2.1.0] - 2021-11-28

### Added

- Add commands to get and check non working days

## [2.0.4] - 2021-06-07

### Changed

- Update formatters after core changes

## [2.0.3] - 2021-04-28

### Fixed

- Backend: fix issue updating localisation (times not timezoned)
- Frontend: fix layout

## [2.0.2] - 2021-04-17

### Fixed

- Fix issue with timezone

## [2.0.1] - 2021-04-12

### Changed

- Improve code quality (lint)
- Improve code confidence (unit tests)
  ### Fixed
- Fix tests

## [2.0.0] - 2020-12-13

### Changed

- Migrate to Python3
- Update after core changes
- Clean and optimize code
- Add unit tests
- Implement NTP time auto-sync if time is invalid at startup (not connected to internet)
- Synchronize Cleep time with system time to the second

## [1.1.0] - 2019-09-30

### Changed

- Update after core update

## [1.0.2] - 2018-10-20

### Fixed

- Fix some js aria warning in console
- Improve logs during timezone update

## [1.0.1] - 2018-10-14

### Fixed

- Fix small issues

## [1.0.0] - 2018-10-08

- First official release
