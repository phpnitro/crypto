# phpnitro/crypto

Hash, HMAC, jetons aléatoires — des noms lisibles sur les fonctions PHP natives.

Fait partie de [PhpNitro](https://github.com/phpnitro/phpnitro) — un framework PHP qui compile vers de vraies apps Android natives (moteur de rendu Canvas, pas de WebView).

## Installation

```bash
composer require phpnitro/crypto
```

## Usage

```php
use Engine\Crypto\Crypto;

Crypto::randomToken(32);
```

## Licence

MIT
