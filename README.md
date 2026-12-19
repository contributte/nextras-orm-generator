![](https://heatbadger.now.sh/github/readme/contributte/nextras-orm-generator/)

<p align=center>
  <a href="https://github.com/contributte/nextras-orm-generator/actions"><img src="https://badgen.net/github/checks/contributte/nextras-orm-generator/master"></a>
  <a href="https://coveralls.io/r/contributte/nextras-orm-generator"><img src="https://badgen.net/coveralls/c/github/contributte/nextras-orm-generator"></a>
  <a href="https://packagist.org/packages/contributte/nextras-orm-generator"><img src="https://badgen.net/packagist/dm/contributte/nextras-orm-generator"></a>
  <a href="https://packagist.org/packages/contributte/nextras-orm-generator"><img src="https://badgen.net/packagist/v/contributte/nextras-orm-generator"></a>
</p>
<p align=center>
  <a href="https://packagist.org/packages/contributte/nextras-orm-generator"><img src="https://badgen.net/packagist/php/contributte/nextras-orm-generator"></a>
  <a href="https://github.com/contributte/nextras-orm-generator"><img src="https://badgen.net/github/license/contributte/nextras-orm-generator"></a>
  <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
  <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
  <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

Generate Nextras ORM entities from an existing database schema with configurable output for together or separated model layouts.

## Versions

| State       | Version | Branch   | PHP      |
|-------------|---------|----------|----------|
| dev         | `^0.7`  | `master` | `>= 8.1` |
| stable      | `^0.6`  | `master` | `>= 8.1` |

## Installation

To install the latest version of `contributte/nextras-orm-generator` use [Composer](https://getcomposer.org).

```bash
composer require --dev contributte/nextras-orm-generator
```

This script does not need to be part of your project, so you can install it anywhere you like and provide a path to the desired directory where entities will be generated.

## Usage

### Generate All Entities Together

```php
$config = [
	'output' => __DIR__ . '/model/together',
	// Other options
];
$factory = new SimpleFactory(
	new TogetherConfig($config),
	new DatabaseAnalyser('mysql:host=127.0.0.1;dbname=nextras_orm_generator', 'root')
);

$factory->create()->generate();
```

### Generate Entities Separately

```php
$config = [
	'output' => __DIR__ . '/model/separated',
	// Other options
];
$factory = new SimpleFactory(
	new SeparateConfig($config),
	new DatabaseAnalyser('mysql:host=127.0.0.1;dbname=nextras_orm_generator', 'root')
);

$factory->create()->generate();
```

You can also see example in our playground at [contributte/playground](https://github.com/contributte/playground/tree/master/nextras-orm-generator).

To try the bundled SQLite example locally, run:

```bash
php examples/together.php
```

## Configuration

This tool is highly configurable. Take a look at [configuration classes](src/Config) for list of all available options.

## Development

See [how to contribute](https://contributte.org/contributing.html) to this package.

This package is currently maintained by these authors.

<a href="https://github.com/f3l1x">
  <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

<a href="https://github.com/dakorpar">
  <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/9303856?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners.html) **contributte** development team.
Also thank you for using this package.
