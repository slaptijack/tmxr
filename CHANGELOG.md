# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.2](https://github.com/slaptijack/tmxr/compare/v0.3.1...v0.3.2) - 2026-12-07

### Other

- *(deps)* bump release-plz/action from 0.5.131 to 0.5.148 ([#67](https://github.com/slaptijack/tmxr/pull/67))

## [0.3.1](https://github.com/slaptijack/tmxr/compare/v0.3.0...v0.3.1) - 2026-07-25

### Other

- *(deps)* bump release-plz/action from 0.5.130 to 0.5.131 ([#57](https://github.com/slaptijack/tmxr/pull/57))
- *(deps)* bump actions/cache from 4 to 6 ([#56](https://github.com/slaptijack/tmxr/pull/56))

## [0.3.0](https://github.com/slaptijack/tmxr/compare/v0.2.0...v0.3.0) - 2026-07-13

### Added

- *(config)* support per-project config for post-create session setup ([#49](https://github.com/slaptijack/tmxr/pull/49))

### Fixed

- *(session)* pass tmux -2 flag before subcommand ([#51](https://github.com/slaptijack/tmxr/pull/51))

### Other

- Close ADR 0003's deferred config limitations before release ([#55](https://github.com/slaptijack/tmxr/pull/55))
- *(tmux)* add smoke test against pinned tmux 3.0 ([#54](https://github.com/slaptijack/tmxr/pull/54))
- *(ci)* add Dependabot for github-actions ecosystem ([#53](https://github.com/slaptijack/tmxr/pull/53))
- *(scripts)* remove bin/t now that tmxr covers its behavior ([#52](https://github.com/slaptijack/tmxr/pull/52))

## [0.2.0](https://github.com/slaptijack/tmxr/compare/v0.1.0...v0.2.0) - 2026-07-10

### Added

- *(session)* size new sessions to the current terminal ([#47](https://github.com/slaptijack/tmxr/pull/47))
- *(session)* force 256-color terminal support on session create/attach ([#46](https://github.com/slaptijack/tmxr/pull/46))
- *(cli)* add shell completion support ([#45](https://github.com/slaptijack/tmxr/pull/45))
- *(cli)* check for minimum supported tmux version in doctor ([#43](https://github.com/slaptijack/tmxr/pull/43))

## [0.1.0](https://github.com/slaptijack/tmxr/releases/tag/v0.1.0) - 2026-07-06

### Other

- *(scripts)* add local check wrapper ([#28](https://github.com/slaptijack/tmxr/pull/28))
- *(github)* wire release-plz tagging/release step into CI ([#26](https://github.com/slaptijack/tmxr/pull/26))
- *(github)* use a PAT for release-plz PR creation ([#23](https://github.com/slaptijack/tmxr/pull/23))
- *(github)* wire release-plz into CI ([#22](https://github.com/slaptijack/tmxr/pull/22))
- *(github)* add continuous integration workflow ([#20](https://github.com/slaptijack/tmxr/pull/20))
- *(architecture)* add architecture decision records ([#19](https://github.com/slaptijack/tmxr/pull/19))
- *(cargo)* bump crate edition to 2024 ([#18](https://github.com/slaptijack/tmxr/pull/18))
- *(release)* document release-plz versioning policy ([#12](https://github.com/slaptijack/tmxr/pull/12))
- *(cli)* add minimal cargo scaffold ([#9](https://github.com/slaptijack/tmxr/pull/9))
- *(docs)* document Cargo as canonical build system ([#6](https://github.com/slaptijack/tmxr/pull/6))
- *(github)* add issue and pull request templates ([#4](https://github.com/slaptijack/tmxr/pull/4))
- *(docs)* add project documentation ([#3](https://github.com/slaptijack/tmxr/pull/3))
- Add t script from slaptijack/src ([#2](https://github.com/slaptijack/tmxr/pull/2))
- add FUNDING.yml
- Initial commit
