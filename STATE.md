# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.4.4 is released (PUC 6.0, Requires PHP 8.1). `develop` carries the fleet "current and consistent" pass: PHPStan at level 5 with a day-one baseline (13 errors), `config.platform.php` pinned to `Requires PHP` 8.1, the fleet exclusion list in `.distignore` and `.gitattributes`, the shared PHPStan workflow, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.
- Work down the PHPStan baseline. Three `set_limit*()` methods in `classes/class-link-injector.php` document an `int` return but return nothing.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-link-injector` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-link-injector check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- No test suite and no npm build.
- Settings use ACF (`acf_add_local_field_group`, `get_field`); PHPStan has no ACF stubs, so those calls sit in the baseline.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
