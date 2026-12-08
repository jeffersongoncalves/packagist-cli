<div class="filament-hidden">

![packagist-cli](https://raw.githubusercontent.com/jeffersongoncalves/packagist-cli/main/art/jeffersongoncalves-packagist-cli.png)

</div>

# packagist-cli

> [!WARNING]
> **Abandoned.** packagist-cli is replaced by **[packagist-rust](https://github.com/jeffersongoncalves/packagist-rust)**: the same `packagist` command, options and credentials file as one native binary, no PHP needed. Install it with `scoop bucket add packagist-rust https://github.com/jeffersongoncalves/packagist-rust` then `scoop install packagist-rust`, or download it from its [releases](https://github.com/jeffersongoncalves/packagist-rust/releases). Run `composer global remove jeffersongoncalves/packagist-cli` first so the two `packagist` commands don't clash. This repository is archived and gets no more updates.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/jeffersongoncalves)

A small CLI to publish and manage your Composer packages on [Packagist](https://packagist.org)
directly from the terminal — submit a new package, force a re-crawl, and inspect what you
have published. It stores your Packagist API token locally in `~/.config/packagist.json`
(`0600`) so you only authenticate once.

Built with [Laravel Zero](https://laravel-zero.com).

<p align="center">
  <a href="https://github.com/jeffersongoncalves/packagist-cli/actions"><img src="https://github.com/jeffersongoncalves/packagist-cli/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a>
  <a href="https://github.com/jeffersongoncalves/packagist-cli/actions"><img src="https://github.com/jeffersongoncalves/packagist-cli/actions/workflows/build.yml/badge.svg" alt="Build" /></a>
  <a href="https://packagist.org/packages/jeffersongoncalves/packagist-cli"><img src="https://img.shields.io/packagist/dt/jeffersongoncalves/packagist-cli" alt="Total Downloads" /></a>
  <a href="https://github.com/jeffersongoncalves/packagist-cli/blob/main/LICENSE"><img src="https://img.shields.io/github/license/jeffersongoncalves/packagist-cli" alt="License" /></a>
  <img src="https://img.shields.io/badge/php-%3E%3D8.3-8892BF" alt="PHP 8.3+" />
</p>

## Installation

```bash
composer global require jeffersongoncalves/packagist-cli
```

Or download the PHAR from the [releases page](https://github.com/jeffersongoncalves/packagist-cli/releases).

## Authentication

Grab your API token from <https://packagist.org/profile/> and store it:

```bash
packagist auth
# or non-interactively
packagist auth --username=you --token=xxxxxxxx
```

The token is written to `$XDG_CONFIG_HOME/packagist.json` (falling back to
`~/.config/packagist.json`) with `0600` permissions.

| Flag | Description |
|------|-------------|
| `--username=` | Packagist username (skips the prompt) |
| `--token=` | Packagist API token (skips the prompt) |
| `--show` | Print the stored credentials (token masked) |
| `--forget` | Remove the stored credentials |

## Commands

### `submit` — register a new package

```bash
packagist submit https://github.com/jeffersongoncalves/laravel-zero-support
# shorthand (assumed GitHub):
packagist submit jeffersongoncalves/laravel-zero-support
```

### `update` — force a re-crawl

```bash
packagist update jeffersongoncalves/laravel-zero-support
# or by repository URL
packagist update https://github.com/jeffersongoncalves/laravel-zero-support
```

### `list` — list a vendor's packages

```bash
packagist list jeffersongoncalves
# defaults to the authenticated username when omitted
packagist list
```

### `info` — inspect a package

```bash
packagist info jeffersongoncalves/laravel-zero-support
```

### `show` — list every published version

```bash
packagist show jeffersongoncalves/filament-ban
# limit the number of versions shown
packagist show jeffersongoncalves/filament-ban --limit=10
```

## Development

```bash
composer install
composer test        # pest + pint --test
composer build       # build the PHAR into builds/
```

## License

MIT © Jefferson Gonçalves
