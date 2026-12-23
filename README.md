# Hyperf Testing

🧪 Drop-in replacement for the `hyperf/testing` component.

Tailored to meet specific needs, especially for advanced testing scenarios.

## Getting Started

### Install

#### Add OpenCodeCo's Composer repository:
```shell
composer config repositories.opencodeco composer https://composer.opencodeco.dev
```

#### Update your `hyperf/testing`:
```shell
composer update hyperf/testing
```
### Running tests in a coroutine

Use the bundled runner, which executes the whole PHPUnit run inside a Swoole coroutine and does not patch or override any PHPUnit class (so it works with any PHPUnit install):

```shell
vendor/bin/co-phpunit
```

With a PHPUnit PHAR or `vendor/bin/phpunit`, tests run outside a coroutine unless you wrap the run in `Swoole\Coroutine\run()` yourself.
