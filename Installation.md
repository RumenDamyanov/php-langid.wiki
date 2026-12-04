# Installation

PHP 8.3 or newer, with the `intl` and `mbstring` extensions.

```bash
composer require rumenx/php-langid
```

```php
use Rumenx\PhpLangid\LanguageDetector;

$detector = new LanguageDetector();
```

The public types are `LanguageDetector`, `DetectorConfig`, `Detection`, `LanguageShare`, `BatchResult`, `FileDetection`, `IndexMode`, `ShareScale`, and `LangidException`.

Back to [Home](Home).
