# Changelog
All notable changes to this project will be documented in this file.

## [0.1.7] - 

## [0.1.6] - 2026-12-04
### Fixed
- fixed env-with-secrets; can now be used with custom paths for secrets

## [0.1.5] - 2026-12-04 
### Added
- add new fpm tasks: read fpm configs without comments: php.ini, php-fpm.conf, www.conf
### Fixed
- fixed env-with-secrets; can now be used with custom paths for secrets

## [0.1.4] - 2026-06-20
### Added
- add `cap fm:version` task that will output addon readme file 
- env-with-secrets : add 2 new tasks : `env:set` and `env:set:diff` - same as `env:upload`/`env:upload:diff` but with remote instead of local .env.smth file

## [0.1.3] - 2025-08-26
### Added
- fix env-with-secrets : fix release_path (latest)
- add `cap fm:readme` task that will output addon readme file
- add `cap fm:readme:tasks` task that will output addon readme file - only tasks part
- improved readme.md docs 

## [0.1.2] - 2025-02-18
### Added
- fix env-with-secrets; add missing php-fpm README text

## [0.1.1] - 2025-02-18
### Added
- add php-fpm tasks

## [0.1.0] - 2025-02-17
### Added
- add generic tasks - documented in README.md
