# Changelog

All notable changes to this extension are documented here. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.8.12] - 2026-11-29

### Added
- PHP 8.5 support. Magento 2.4.9 runs on PHP 8.5; the module was linted and its unit tests pass on PHP 8.5 with no deprecation notices.

### Fixed
- Unit tests no longer call `setAccessible()` on reflection objects, which has had no effect since PHP 8.1 and is deprecated in PHP 8.5, and a test helper declares its nullable parameter explicitly.

## [1.8.11] - 2026-10-30

### Changed
- Released under the MIT License: this module is free and open-source software.

## [1.8.10] - 2026-10-07

### Fixed
- Bulk Meta Editor: on Categories and CMS Pages, filtering or sorting by the SKU and Name columns no longer fails with "attribute name is invalid". Each column now uses the field of the selected entity type (categories: URL key and name; CMS pages: identifier and title), and the Identifier and Page Title filters also work on products.
