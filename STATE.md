# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now

2.2.3 is the PHP guard release (`php-guard.php`, minimum PHP 8.1). It also ships the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (3 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored. Composer deps were already current (PUC 6.0, deployable-guard 1.2.0).

## Next

Nothing planned.

## Blocked / waiting on

Nothing.

## Verify

- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- maidemoimport.test, larrybrownsports.test and morgastudio.test symlink this repo: plugin active, homepage 200.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- All the PHP lives in `mai-icons.php`. The icons ship as SVG sprites in `icons/sprites/`. There is no test suite and no build.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
