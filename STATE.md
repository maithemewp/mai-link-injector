# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

1.4.6 is released. It adds the shared PHP guard (`php-guard.php`), which turns the plugin off with a notice on PHP older than 8.1. PHPStan runs at level 5 with a baseline (13 errors).

## Next

- Work down the PHPStan baseline. Three `set_limit*()` methods in `classes/class-link-injector.php` document an `int` return but return nothing.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- No test suite and no npm build.
- Settings use ACF (`acf_add_local_field_group`, `get_field`); PHPStan has no ACF stubs, so those calls sit in the baseline.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
