# Contributing to Resonance

Thanks for working on Resonance. It is a small, single-purpose service that many other projects depend on for real-time delivery, so the bar for changes is deliberately high: correctness and event-loop safety come before everything else.

Please read this whole document before your first contribution.

## Golden rule — the event loop is single-threaded

Reverb runs a single-threaded ReactPHP event loop. **Any blocking I/O (database, HTTP, filesystem) on the per-connection or per-message path stalls every connected client across every project.**

- The only permitted DB access on the hot path is the bounded, lazy cache refresh in `DatabaseApplicationProvider`.
- `findByKey()` (per new connection), `findById()` (per broadcast), and `all()` (per restart) must read from the in-process cache, never issue a query inline.
- If a change touches the provider or anything the event loop calls, call it out explicitly in your PR and make sure it is covered by the provider tests and exercised under load.

If you are unsure whether something runs on the hot path, assume it does and ask.

## Getting set up

```bash
git clone git@github.com:Akaal-Creatives/resonance.git
cd resonance
composer install
pnpm install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

Requirements: PHP 8.2+, PostgreSQL, Composer, and pnpm (never npm).

## Branching & workflow

- `main` is the development branch. Branch from it.
- `stage` / `stage/*` = staging (merged from `main`); `release` / `release/*` = production (merged from `stage`).
- **Never commit directly to `stage` or `release`.**
- Name feature branches `feature/{short-description}`; fixes `fix/{short-description}`.
- Keep PRs focused — one logical change per PR. Do not bundle unrelated refactors or a driver migration into a functional change.

## Commit messages — Conventional Commits

Format: `type(scope): description` — imperative mood, lowercase, no trailing full stop, ≤ 72 chars.

| Type | Use for |
|---|---|
| `feat` | new capability |
| `fix` | bug fix |
| `refactor` | behaviour-preserving restructure |
| `perf` | performance |
| `test` | tests only |
| `docs` | documentation |
| `chore` | tooling, deps, config |

Example: `feat(provider): add stale-cache fallback on refresh failure`

No AI attribution, signatures, `Co-Authored-By`, or emojis in commits or code.

## Coding standards

- **PSR-12**, enforced by Laravel Pint.
- `declare(strict_types=1)` in every PHP file; explicit return types on every method.
- Thin controllers → service / action classes; one action per controller method.
- Enums over string constants; Eloquent or the Query Builder only — no raw SQL.
- Explicit `$fillable` on every model.
- **Never modify the database schema directly** — always a migration.
- Secrets use the Eloquent `encrypted` cast. Never log a secret; never render one outside the create/rotate moment.
- UK English in code comments, docs, and commit messages.

## Testing

All of these must pass before you open a PR:

```bash
./vendor/bin/pint --test        # code style
./vendor/bin/phpstan analyse    # static analysis
php artisan test                # test suite
```

What we expect covered:

- **Provider unit tests** — the found / not-found / disabled / soft-deleted / stale-cache / refresh-failure paths. A missing or disabled app must throw `Laravel\Reverb\Exceptions\InvalidApplication`.
- **Integration test** — boots `reverb:start` with seeded apps and completes a real Pusher-protocol connect + private-channel auth + broadcast round trip.
- **Load test** — for changes affecting the hot path, run the k6 / artillery script at ≥ 2× combined peak connections, including a run during a forced cache refresh.

Test-database isolation: use a table prefix; teardown drops only prefix-matched tables. Never truncate the full database.

## Pull requests

Before requesting review, confirm:

- [ ] Pint, PHPStan, and the test suite are green locally.
- [ ] New/changed behaviour has tests.
- [ ] No blocking I/O was introduced on the event-loop path (state this explicitly if the provider was touched).
- [ ] No secrets are logged or exposed; audit-logged actions still log actor/time/app/action.
- [ ] Migrations are additive and reversible where practical; no direct schema edits.
- [ ] Docs (`README.md`, `resonance-requirements.md`) updated if behaviour or setup changed.
- [ ] Commit messages follow Conventional Commits.

A reviewer will check the event-loop-safety item specifically — expect questions there.

## Reporting bugs & security

- **Bugs:** open a GitHub issue with steps to reproduce, expected vs actual behaviour, and relevant logs (secrets redacted).
- **Security vulnerabilities:** do **not** open a public issue. Email the maintainers directly. Resonance holds every consumer project's realtime credentials, so treat anything touching secret handling, `APP_KEY`, or the audit log as security-sensitive.

## Questions

Not sure whether a change is safe on the hot path, or how a consumer migration should be sequenced? Ask before building — the internal requirements document (`.tmp/resonance-requirements.md`) is the source of truth, and the maintainers would rather answer early than review a reworked PR.
