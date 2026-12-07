# Breaking changes: 5 -> main

Compared: `5` (cdf77c7) -> `main` (fbe2f45), generated 2026-12-07.

## Summary

The only breaking change is that the module now requires `silverstripe/admin` ^3.0 (Silverstripe 6) instead of ^2.0.

## Breaking changes

### Composer

- `silverstripe/admin` requirement raised from `^2.0` to `^3.0` in `composer.json`. Sites still on `silverstripe/admin` 2.x (Silverstripe CMS 5) cannot install this branch. Fix: upgrade the site to the framework/CMS version that uses admin 3.x before switching, or stay on branch `5`.
- `sunnysideup/sswebpack_engine_only` (dev requirement only) changed from `5.x-dev` to `dev-main`. This only affects people developing this module, not normal installs.
