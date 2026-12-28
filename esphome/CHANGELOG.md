# Changelog for ESPHome firmware

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.1] - 2026. 12. 28

### Changed

- Changed the unit of measurement of the Ambient Light sensor from lux to lx

## [1.4.0] - 2026. 11. 03

### Added

- Added current energy price to the TFT display
  - It displays as a separate page with the production data and it's always
    on the status bar as well

### Changed

- Import/export bar now always displays at least one bar to indicate direction
- The TFT display fonts only include the characters that are actually used,
  making the firmware smaller
- Changed the SPI frequency of the TFT display, so display communication blocks
  the main loop less

### Fixed

- The API request now runs in a background task, so slow requests,
  DNS lookups or TLS handshakes no longer block the main loop
  - The connection to the API is kept alive between updates
    making the requests faster
- The API error icon is now shown when the API can't be reached at all
  (connection error or timeout), not only on an error response
- The Home Assistant update check no longer runs twice on every boot
- Fixed the dashboard imported configuration failing to compile, because the
  font files couldn't be found
- Fixed the positioning of some items on the TFT display

## [1.3.1] - 2026-08-09

### Fixed

- Fixed an issue with the Home Assistant update module on dashboard imported
  installations
- Changed YAML code to fix display initialization

### Changed

- Changed default device name from `energy-display` to `huenergydisplay`
- Changed YAML format of image resources according to ESP Home upstream changes

## [1.3.0] - 2026-08-02

### Changed

- Changes API paths according to the 1.0.0 version of HUEnergyAPI
- Esphome dependency changes

## [1.2.0] - 2026-01-05

### Changed

- Some of the production type logos were changed (gas, oil, coal, other)
- The production type logos has different colors now instead of all being red
- Fine tuned the HTTP request's parameters to prevent unwanted restarts

## [1.1.0] - 2026-01-04

### Added

- Added settings for different solar modes
  - Now you can choose, how the `System Load`, `Production` and `Solar` displays
    display the Industrial and Prosumer solar data

### Changed

- Changed the solar value source from estimated to ultra-short-term forecast
  - The availability of the estimated values is not reliable, sometimes it
    doesn't updated for more then an hour.
- Changed the CPU frequency to 240 MHz

### Fixed

- Fixed an issue which caused the display to restart without reason

## [1.0.1] - 2025-12-21

### Breaking change

- The device will use the MD5 hash of the MAC address as the API Key,
  instead of a separately provided API Key

### Changed

- The default state of the displays is ON, so they will be on in the factory
  configuration
- Time is only displayed on the TFT display if it's correct (synchronized)
- Moved the error icons on the statusbar one position to the right

### Fixed

- Fixed an issue, where changin the display data to `gas`, didn't change
  the TFT display to the correct page

## [1.0.0] - 2025-12-17

- Initial version
