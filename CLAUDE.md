# CLAUDE.md

Guidance for Claude Code in this repository. Deep references live under `.claude/docs/`.

## What this is

`msstc4php/vo-documents`: value objects for identity documents and personal names, with ICAO 9303 Latin names.
PHP >= 8.4. Namespace `MSSTC4PHP\ValueObject\Documents\`. Framework-agnostic; Doctrine storage is the separate
`vo-documents-doctrine` bridge. Requirements and plans live under `docs/`.

## Common commands

Local install against the sibling `../vo-base`: `COMPOSER=composer-local.json composer update
--ignore-platform-req=php`. In CI the install is `composer-ci.json`.

`composer-local.json` is gitignored. Create it from `composer-ci.json`: copy the file and add a `repositories` array with the path repository
`{"type": "path", "url": "../vo-base", "options": {"symlink": true}}`, and require
`msstc4php/vo-base` as `dev-main as 1.4.0`.

- `COMPOSER=composer-local.json make check`, `make test`, `make infection`, `make fix`.

`composer-ci.lock` (written by `make install-ci`) is not ignored, because `.gitignore` is a byte-identical template;
delete it after a CI-profile install and never commit it.

## Standard

Tool configuration is byte-identical to the `php84` templates of `msstc4symfony/bundle-standard`; CI's `templates` job
enforces it. Do not edit `.php-cs-fixer.dist.php`, `rector.php`, `phpstan*.neon`, `phpunit.xml.dist`,
`infection.json5`, `Makefile` or `.gitignore` here. The hex layout of that standard does not apply.

Exception messages never contain the input or any part of it.

## MRZ gotchas

- `Icao\Mrz\MachineReadableZone` implements `HasSex` (`<` is `Sex::Unspecified`, `X` refused) but not `HasBirthDate` (century unknown); dates take a caller-supplied reference. vo-base `^1.3` re-validates it on unserialize; national names do it through `Internal\ReparsesThroughCodec`.
- The documents implement vo-base's `Contract\Maskable` (the package's own was removed in 1.0). `MachineReadableZone`
  implements vo-base 1.4's `ResolvesConcreteClass` (its own `from()` picks the format) and `Codecs` its
  `ProvidesCodecs` (vo-base `^1.4`).

## Releasing

1.x follows the README "Backward compatibility" section: no refusal of a value an earlier 1.x accepted, frozen
`MAX_LENGTH`, payload keys and enum cases. Tag vo-documents first; `vo-documents-doctrine` requires `^1.0` and its
minimal CI job installs the tagged release.
