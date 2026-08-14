# Workers PHP

PHP 8.5 and Laravel running inside Cloudflare Workers V8 isolates. No servers,
no containers: the Zend Engine is compiled to WebAssembly and lives in the
isolate, and D1, KV, R2, Queues and Durable Objects sit behind standard
Laravel drivers.

Live proof: **[workersphp.dev](https://workersphp.dev)** is a Laravel app
served by this runtime in production.

## Where everything lives

| Repository | What it is |
|---|---|
| [core](https://github.com/workersphp/core) | The monorepo: runtime, Laravel adapter, deploy CLI, wasm build recipe, docs. Start here; all issues and pull requests belong here. |
| [laravel-bridge](https://github.com/workersphp/laravel-bridge) | Read-only Packagist mirror of the composer package. It syncs itself from core. |

## Try it

From inside a Laravel app, with a Cloudflare account and `wrangler login`:

```sh
composer require workersphp/laravel-bridge
npm install -D @workersphp/cli
npx workersphp deploy --app . --name my-app --d1 my-db
```

## Packages

| Package | Registry |
|---|---|
| [workersphp/laravel-bridge](https://packagist.org/packages/workersphp/laravel-bridge) | Packagist |
| [@workersphp/cli](https://www.npmjs.com/package/@workersphp/cli) | npm |
| [@workersphp/runtime](https://www.npmjs.com/package/@workersphp/runtime) | npm |
| [@workersphp/laravel](https://www.npmjs.com/package/@workersphp/laravel) | npm |
| [@workersphp/php-wasm-jspi](https://www.npmjs.com/package/@workersphp/php-wasm-jspi) | npm |

Workers PHP is a community project. It is not affiliated with or endorsed by
Cloudflare or Laravel.
