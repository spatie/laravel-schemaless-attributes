# Changelog

All notable changes to `laravel-schemaless-attributes` will be documented in this file

## 2.6.1 - 2026-12-18

### What changed

- Fix valid JSON strings containing unescaped URLs, Unicode, or whitespace being stored as `null` in #126. Thanks @codemaster844!
- Add regression coverage for unchanged JSON encoding, arrays, empty objects, and numeric object keys.

Previously supported values keep their existing encoding. Invalid and scalar values keep their existing behavior.

This patch was released from `release/2.6.1`, based on 2.6.0, and retains 2.6.0’s PHP and Laravel runtime requirements. Main’s unreleased requirement changes are excluded.

**Full changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.6.0...2.6.1

## 2.6.0 - 2026-02-21

### What's Changed

- Add Laravel 13 support

## 2.5.2 - 2026-02-09

### What's Changed

* Update issue template by @AlexVanderbist in https://github.com/spatie/laravel-schemaless-attributes/pull/119
* PHP 8.5 tests by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/120
* Fix #121: throw JsonException for non-JSON-encodable values by @freekmurze in https://github.com/spatie/laravel-schemaless-attributes/pull/122

### New Contributors

* @AlexVanderbist made their first contribution in https://github.com/spatie/laravel-schemaless-attributes/pull/119

**Full Changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.5.1...2.5.2

## 2.5.1 - 2025-02-10

### What's Changed

* PHP 8.4, 8.3 tests by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/117
* Laravel 12.x Support by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/118

**Full Changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.5.0...2.5.1

## 2.5.0 - 2024-02-29

### What's Changed

* Fix tests bagde by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/103
* Laravel 11 Support by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/116

**Full Changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.4.0...2.5.0

## 2.4.0 - 2023-01-14

### What's Changed

- PHP 8.2 Build by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/99
- Refactor tests to Pest by @alexmanase in https://github.com/spatie/laravel-schemaless-attributes/pull/100
- Laravel 10.x Support by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/101

### New Contributors

- @alexmanase made their first contribution in https://github.com/spatie/laravel-schemaless-attributes/pull/100

**Full Changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.3.0...2.4.0

## 2.3.0 - 2022-01-12

## What's Changed

- Update .gitattributes by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/95
- Allow Laravel 9

**Full Changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.2.0...2.3.0

## 2.2.0 - 2021-12-06

## What's Changed

- add typehinting by @Nielsvanpach in https://github.com/spatie/laravel-schemaless-attributes/pull/93

## New Contributors

- @Nielsvanpach made their first contribution in https://github.com/spatie/laravel-schemaless-attributes/pull/93

**Full Changelog**: https://github.com/spatie/laravel-schemaless-attributes/compare/2.1.1...2.2.0

## 2.1.1 - 2021-11-09

- improve edge case

## 2.1.0 - 2021-11-08

- Scope retrieving models with operator by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/89

## 2.0.1 - 2021-11-06

- Update README.md by @markinigor in https://github.com/spatie/laravel-schemaless-attributes/pull/82
- Document retrieving models via nested attributes by @EricBusch in https://github.com/spatie/laravel-schemaless-attributes/pull/83
- Fix the wrong trait initializer in readme by @lava83 in https://github.com/spatie/laravel-schemaless-attributes/pull/88
- Support json string on cast setter by @erikn69 in https://github.com/spatie/laravel-schemaless-attributes/pull/90

## 2.0.0 - 2021-04-09

- require PHP 8+
- use PHP 8 syntax where possible
- drop support for PHP 7
- drop support for Laravel 6
- implement `spatie/laravel-package-tools`
- implement custom class attribute casting

## 1.8.3 - 2020-11-04

- allow PHP 8.0

## 1.8.2 - 2020-09-14

- improve behaviour for isset() and empty()

## 1.8.1 - 2020-08-09

- support Laravel 8

## 1.8.0 - 2020-08-26

- add trait with multi-column support with tests (#65)

## 1.7.1 - 2020-03-18

- fix `getRawSchemalessAttributes()` must be of the type array (#60)

## 1.7.0 - 2020-03-02

- Add Laravel 7 support

## 1.6.0 - 2019-09-04

- Add Laravel 6 support

## 1.5.0 - 2019-08-21

- extend `Collection`

## 1.4.0 - 2019-02-27

- drop support for PHP 7.1

## 1.3.1 - 2019-02-01

- use Arr:: and Str:: functions

## 1.3.0 - 2018-10-29

- add array support to `set`

## 1.2.0 - 2018-09-11

- add support for wildcards

## 1.1.3 - 2018-07-11

- removed unused `spatie/string` dependency

## 1.1.2 - 2018-05-22

- implement `Arrayable`

## 1.1.1 - 2018-05-22

- return to `schemalessAttributes` macro

## 1.1.0 - 2018-05-15

- added support for setting default values

## 1.0.0 - 2018-05-11

- initial release
