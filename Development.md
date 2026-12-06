# Development

```bash
composer install
composer quality
```

`composer quality` runs Pest, PHPStan at level 8, and PHPCS (PSR-12). CI runs the tests on PHP 8.3, 8.4, and 8.5, and uploads coverage from 8.4.

`tests/fixtures/samples.json` is shared with [rumenx-langid](https://github.com/RumenDamyanov/rust-langid) and [go-langid](https://github.com/RumenDamyanov/go-langid). All three assert the same basis-point rows for those samples.

The trigram tables in `data/` come from public-domain UDHR translations. Regenerate them from the packages workspace with `langid/tools/build_profiles.py`.

Check the wiki pages with:

```bash
wiki/scripts/update-wiki.sh
```

`--push` publishes `wiki/pages` to the GitHub wiki. Turn the wiki on and create one page in the browser before the first push.

See [Home](Home).
