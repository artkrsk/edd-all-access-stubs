# EDD All Access stubs

Auto-generated PHPStan / IDE stubs for [EDD All Access](https://easydigitaldownloads.com/downloads/all-access/).
Self-contained (safe to `require_once`), so PHPStan can resolve `edd_all_access_get_all_access_downloads`,
`edd_all_access_product_download_url`, and the rest of the EDD All Access type surface without the plugin installed.

## Usage with PHPStan

Install the package, which brings the other stubs with it:

```bash
composer require --dev arts/edd-all-access-stubs
```

Add to your `phpstan.neon`:

```neon
parameters:
    scanFiles:
        - vendor/php-stubs/wordpress-stubs/wordpress-stubs.php
        - vendor/arts/easy-digital-downloads-stubs/easy-digital-downloads-stubs.php
        - vendor/arts/edd-recurring-stubs/edd-recurring-stubs.php
        - vendor/arts/edd-software-licensing-stubs/edd-software-licensing-stubs.php
        - vendor/arts/edd-all-access-stubs/edd-all-access-stubs.php
```

Use `scanFiles`, not `bootstrapFiles`: PHPStan runs bootstrap files as PHP, and the EDD All Access stubs call WordPress functions that would have to be loaded first.

Then run PHPStan with a rule level and more memory than PHP's default 128 MB:

```bash
vendor/bin/phpstan analyse src --level=5 --memory-limit=1G
```

## Regenerating

Point `.env` at an EDD All Access checkout (see `.env.example`), then:

```bash
composer install
composer generate
```

The generator scans the plugin source with `php-stubs/generator`, strips stray code, neutralizes
`abstract` methods, injects the `EDD_ALL_ACCESS_*` constants, and appends empty stubs for any
referenced-but-missing parent type so the output loads cleanly on its own. EDD core, EDD Software
Licensing, and EDD Recurring symbols are resolved through their own stub packages (preloaded during
generation) rather than re-stubbed, so the output can be loaded alongside them without redeclaration.
