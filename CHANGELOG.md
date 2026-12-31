# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [1.2.3] - 31-12-2026

- Fixed the fields `Email` and `FacilityNetUsername` in the field mapping: they used the ID of a system in another HelloID environment, and `Email` a fixed mail domain. They use `MicrosoftActiveDirectory` again, as in version 1.1.0
- Fixed the field `Code` in the field mapping: it had a fixed `S` in front of the external ID, so the correlation in the README could not find the person

## [1.2.2] - 16-04-2026

- Updated readme
- Added latest workflows

## [1.2.1] - 23-03-2026

- Added unarchiving when a Person is archived and needs to be created again

## [1.2.0] - 10-02-2026

- Changed authentication method.
- Added resources based on CostCenter
- Added importscript
- Added Enable and Disable
- Updated readme

## [1.1.0] - 10-12-2024

- Added option to rename resources.
- Updated readme.

## [1.0.0] - 01-11-2024

This is the first official release of _HelloID-Conn-Prov-Target-Planon-Persons_. This release is based on template version _1.2.0_.

### Added

### Changed

### Deprecated

### Removed
