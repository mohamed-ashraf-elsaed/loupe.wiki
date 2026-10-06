# Testing

This page shows you how to run Loupe's tests on your machine. The full testing guide, with every test file and the Vitest and PHPUnit configuration, is [docs/TESTING.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/TESTING.md).

## Contents

- [The three kinds of tests](#the-three-kinds-of-tests)
- [Prerequisites](#prerequisites)
- [Run the JavaScript tests](#run-the-javascript-tests)
- [Run the Laravel tests](#run-the-laravel-tests)
- [Run the stranger test](#run-the-stranger-test)
- [Troubleshooting](#troubleshooting)
- [Reference](#reference)
- [Next steps](#next-steps)

## The three kinds of tests

| Kind | Tool | Covers |
|---|---|---|
| JavaScript tests | [Vitest](https://vitest.dev/) | The TypeScript packages: `shared`, `sdk`, `server`, `mcp`, `dashboard`, `extension` and `hub` |
| Laravel tests | PHPUnit with Orchestra Testbench, a package that boots a Laravel application inside a package's test suite | The `loupekit/laravel` package, with a 100% line-coverage gate |
| Stranger test | `packages/laravel/bin/stranger-test.sh` | Installs the Laravel package into a new Laravel app, the way a first-time user would, and checks the first run |

### Which database the tests use

- **Server and Hub tests.** These use PGlite, a build of PostgreSQL that runs inside the Node.js process, in memory. The test files set `LOUPE_PG_DIR=memory://` (server) or `HUB_PG_DIR=memory://` (Hub), and `db.ts` then opens `new PGlite("memory://")`.
- **Laravel tests.** These use SQLite `:memory:`. `phpunit.xml.dist` sets `DB_CONNECTION=testing`, and `tests/TestCase.php` defines the `testing` connection as SQLite with the database `:memory:`.

> **Warning:** The server and Hub use PGlite only when `DATABASE_URL` is **unset**. When `DATABASE_URL` is set, `packages/server/db.ts` and `packages/hub/db.ts` connect to that PostgreSQL database instead, and the tests do not clear it. If your shell exports `DATABASE_URL`, run the JavaScript tests with `env -u DATABASE_URL npm test`, or run `unset DATABASE_URL` first.

## Prerequisites

| Tool | Needed for |
|---|---|
| Git | Cloning the repository |
| Node.js 24 with npm (the version CI uses) | The JavaScript tests |
| PHP 8.2 or later with the `mbstring`, `pdo_sqlite` and `sqlite3` extensions. CI tests PHP 8.2, 8.3 and 8.4. Laravel 13 needs PHP 8.3 or later. | The Laravel tests and the stranger test |
| [Composer](https://getcomposer.org/), the PHP package manager | The Laravel tests and the stranger test |
| A PHP coverage driver: [PCOV](https://github.com/krakjoe/pcov) or [Xdebug](https://xdebug.org/). Both are PHP extensions that record which lines a test run executes. | `composer test:coverage` and `composer test:coverage-100` only |
| `curl`, `python3` and network access | The stranger test only |

Clone the repository and change into it:

```bash
git clone https://github.com/mohamed-ashraf-elsaed/loupe.git
cd loupe
```

Every command on this page runs from the repository root unless a step says otherwise.

## Run the JavaScript tests

1. Install the dependencies:

   ```bash
   npm ci
   ```

   The command exits with status 0 and prints no `npm error` lines.

2. Build the shared package. The other packages import `@loupekit/shared` from its `dist` folder, so the tests fail without it.

   ```bash
   npm run build:shared
   ```

   The command exits with status 0 and prints no errors.

3. Run the tests:

   ```bash
   npm test
   ```

   You should see a Vitest summary like this, where `<N>` and `<M>` are the counts on your run:

   ```text
    Test Files  <N> passed (<N>)
         Tests  <M> passed (<M>)
   ```

Test files run in Node by default. A file that needs a browser DOM starts with `// @vitest-environment happy-dom`. happy-dom is a JavaScript implementation of the browser DOM for Node.js.

### Verify

Run `echo $?` right after `npm test`. You should see `0`. Any failed test file makes the status non-zero.

## Run the Laravel tests

1. Change into the package folder:

   ```bash
   cd packages/laravel
   ```

2. Install the package's dependencies. `composer.lock` is not committed, so Composer resolves the newest versions that `composer.json` allows.

   ```bash
   composer install
   ```

   You should see Composer finish with `Generating autoload files` and exit with status 0.

3. Run the tests:

   ```bash
   composer test
   ```

   You should see PHPUnit end with a line in this form, where `<N>` and `<M>` are the counts on your run:

   ```text
   OK (<N> tests, <M> assertions)
   ```

4. Optional: run the coverage gate that CI runs. This needs PCOV or Xdebug.

   ```bash
   composer test:coverage-100
   ```

   You should see these two lines at the end:

   ```text
   Line coverage: <PERCENT>% (<COVERED>/<TOTAL>)
   Coverage threshold met.
   ```

   If coverage is below 100%, the script instead writes `Coverage <PERCENT>% is below the required 100.00%` to standard error and exits with status 1.

5. Return to the repository root:

   ```bash
   cd ../..
   ```

### Verify

Run `echo $?` right after `composer test`. You should see `0`.

## Run the stranger test

The stranger test installs your working tree of `packages/laravel` into a new Laravel app through a Composer path repository: a repository entry that points Composer at a local folder instead of Packagist. It does not use the Packagist release. It writes only to a temporary directory and deletes it when it exits.

1. From the repository root, run the test:

   ```bash
   bash packages/laravel/bin/stranger-test.sh
   ```

   The script prints seven numbered steps, from `1/7` to `7/7`, with a `✓` line for each check that passes. On success the last line reads `✅ stranger test passed — a brand-new install works end to end`.

2. Optional: run it against a specific Laravel major version:

   ```bash
   STRANGER_LARAVEL=<MAJOR> bash packages/laravel/bin/stranger-test.sh
   ```

   Replace `<MAJOR>` with a Laravel major version, for example `12`. The script then creates the app from `laravel/laravel:^<MAJOR>.0`.

You can also run `composer stranger-test` from `packages/laravel`.

### Verify

Run `echo $?` right after the script. `0` means every check passed. Any other value means it failed. The exit status is the reliable signal; the final line is not always printed:

- If the run reaches the assertions in step `7/7`, each failed check prints a `✗` line, and the last line reads `❌ stranger test failed — see the ✗ lines above`.
- If `composer create-project`, `composer install` in the new app, or `php artisan serve` fails, the script prints a `✗` line and the tail of a log, then exits with status 1.
- The script runs under `set -euo pipefail`, so if `php artisan key:generate`, `composer require` or `php artisan migrate` fails, it stops at once with no summary line.

The `✓`, `✗`, `✅` and `❌` lines are coloured with ANSI escape codes. If you capture the output to a file, each summary line starts with an escape sequence, not with the emoji.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Vitest fails to import `@loupekit/shared`. | `packages/shared` has no `dist` folder yet. | Run `npm run build:shared`, then run `npm test` again. |
| The server or Hub tests print `Postgres via DATABASE_URL`. | `DATABASE_URL` is set in your shell, so the tests connect to that database instead of PGlite. | Stop the run. Run `env -u DATABASE_URL npm test`. |
| `composer test:coverage` or `composer test:coverage-100` fails with a PHPUnit warning that no code coverage driver is available. | No coverage driver is loaded. `phpunit.xml.dist` sets `failOnWarning="true"`, so the warning fails the run. | Install PCOV or Xdebug, and check that `php -m` lists it. |
| `Coverage <PERCENT>% is below the required 100.00%` | Some lines in `src/` are not run by any test. | Add tests for those lines. `composer test:coverage` prints the coverage report. |
| The stranger test prints `the app never came up — see the log below`. | Another process is using port 8791. | Run `STRANGER_PORT=<FREE_PORT> bash packages/laravel/bin/stranger-test.sh`, where `<FREE_PORT>` is an unused port. |
| The stranger test prints `composer create-project laravel/laravel:^13.0 failed` or `composer install in the fresh app failed` on PHP 8.2. | Laravel 13 needs PHP 8.3 or later. | Use PHP 8.3 or later, or set `STRANGER_LARAVEL=12`. |
| The stranger test prints `composer create-project … failed` for another reason. | The script has no network access. | Check your connection, then run it again. |

For more symptoms, see [Troubleshooting in docs/TESTING.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/TESTING.md#troubleshooting).

## Reference

### npm scripts

Run these from the repository root.

| Command | What it does |
|---|---|
| `npm test` | Runs `vitest run` once over `packages/**/test/**/*.test.ts` |
| `npm run test:watch` | Runs `vitest` in watch mode |
| `npm run test:coverage` | Runs `vitest run --coverage` (v8) and writes reports to `coverage/` |
| `npx vitest run packages/<PACKAGE>` | Runs one package's tests. Replace `<PACKAGE>` with a folder under `packages/`, for example `sdk` or `hub` |
| `npm run typecheck` | Type-checks the SDK only. It is not part of `npm test` |

### Composer scripts

Run these from `packages/laravel`.

| Command | What it does | Needs a coverage driver |
|---|---|---|
| `composer test` | Runs `phpunit` | No |
| `composer test:coverage` | Runs `phpunit --coverage-text` | Yes |
| `composer test:coverage-100` | Runs PHPUnit with a Clover report (an XML coverage format) at `build/clover.xml`, then `php bin/check-coverage.php build/clover.xml 100` | Yes |
| `composer stranger-test` | Runs `bin/stranger-test.sh` | No |

### Stranger test environment variables

| Variable | Type | Default | Effect | Example |
|---|---|---|---|---|
| `STRANGER_LARAVEL` | Integer, a Laravel major version | Unset: the current `laravel/laravel` | Creates the app from `laravel/laravel:^<STRANGER_LARAVEL>.0` | `STRANGER_LARAVEL=12` creates the app from `laravel/laravel:^12.0` |
| `STRANGER_PORT` | Integer, a TCP port | `8791` | Port for `php artisan serve` | `STRANGER_PORT=8800` |

### What CI runs

| Workflow | Runs on | What it runs |
|---|---|---|
| `CI` (`.github/workflows/ci.yml`) | Every push to `main` and every pull request | Node 24, then `npm ci`, `npm run build:shared` and `npm test` |
| `laravel-package` (`.github/workflows/laravel.yml`), job `test` | Pushes to `main` and pull requests that change `packages/laravel/**` or the workflow | `composer run test:coverage-100` with PCOV on PHP 8.2, 8.3 and 8.4 against Laravel 11, 12 and 13, except PHP 8.2 with Laravel 13 (8 jobs) |
| `laravel-package`, job `stranger` | Same as above | `bin/stranger-test.sh` on PHP 8.2 with Laravel 12, and PHP 8.4 with Laravel 13 |

## Next steps

- [docs/TESTING.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/TESTING.md): what each test file checks, the Vitest and PHPUnit configuration, and coverage.
- [Releases & Versioning](Releases): how a tested change is tagged and published.
- [Architecture](Architecture): how the packages under test fit together.
