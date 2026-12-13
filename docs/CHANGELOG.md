# Changelog

All notable changes to this project are documented in this file.

## Table of contents

- [[Unreleased]](#unreleased)
- [[2.0.1] - 2026-12-13](#201---2026-12-13)
- [[2.0.0] - 2026-11-21](#200---2026-11-21)
- [[1.7.1] - 2026-11-16](#171---2026-11-16)
- [[1.7.0] - 2026-11-13](#170---2026-11-13)
- [[1.6.1] - 2026-10-30](#161---2026-10-30)
- [[1.6.0] - 2026-10-27](#160---2026-10-27)
- [[1.5.1] - 2026-10-21](#151---2026-10-21)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.1] - 2026-10-13](#141---2026-10-13)
- [[1.4.0] - 2026-10-09](#140---2026-10-09)
- [[1.3.0] - 2026-10-07](#130---2026-10-07)
- [[1.2.0] - 2026-10-06](#120---2026-10-06)
- [[1.1.0] - 2026-10-06](#110---2026-10-06)
- [[1.0.0] - 2026-10-06](#100---2026-10-06)

## [Unreleased]

## [2.0.1] - 2026-12-13

### Changed

- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and a forward-compatibility workflow runs the suite on PHP 8.6 and on Symfony 8.2.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Demo: Symfony 8.2.

## [2.0.0] - 2026-11-21

### Removed

- **BREAKING (Composer):** `nowo-tech/seo-kit-bundle` is no longer required (REQ-ARCH-001 rule 8, announced in UPGRADING "To 1.7.0", "Prepare for 2.0"). It moves to `suggest` (the SeoKit bridge, `SeoKitRobotsGroupsProvider`) and stays in `require-dev`; `conflict` refuses SeoKit below 1.11. No code change: the bridge has been registered only when SeoKit is installed since 1.7.0. Apps that use SeoKit run `composer require nowo-tech/seo-kit-bundle` (see UPGRADING)

### Changed

- `extra.branch-alias` `dev-main` is `2.x-dev` (was a stale `1.5.x-dev`)
- CI: new job "Without SeoKit" removes the package and runs a kernel test of the real extension without it (llms.txt served, audit passes, no bridge service); `ci.yml` also runs on the `1.x` maintenance branch
- Docs: ARCHITECTURE "SeoKit bridge (optional since 2.0)" and the REQ-ARCH-001 summary (rule 8 ✅), INSTALLATION, README, supported versions
- Demo: `nowo-tech/ui-kit-bundle` is required by the demo; its page renders in UiKit's admin layout (masthead with the active item, page header, card) with the default theme (REQ-DEMO-014).

### Security

- 1.x support after 2.0.0: security fixes for 6 months; Moderate and above are backported to the last 1.x minor, Low ones are fixed in 2.x only (`.github/SECURITY.md`, `docs/SECURITY.md`)

## [1.7.1] - 2026-11-16

### Security

- robots.txt: runtime extra AI user agents (`GeoRuntimeConfigInterface::extraAiUserAgents()`, `geo.extra_ai_user_agents`) must now be a single user-agent token (letters, digits, `-`, `_`, `.`, `/`; at most 128 characters). Values with line breaks, control characters or other characters are dropped with a logged warning instead of being written to robots.txt, so a stored value can no longer add its own robots.txt lines (RI3-L1). `CrawlerRobotsGroupsProvider` takes an optional PSR-3 logger as third constructor argument (wired to `@?logger`)

### Changed

- Spec Kit: `specs/001-baseline/code-inventory.md` maps `AiRobotsGroupsProviderInterface` and `CrawlerRobotsGroupsProvider` (19/19 production files) (REQ-SPECKIT-001/003)
- README: Tests and coverage marks TS/JS and Python as N/A (REQ-TEST-007)
- CI: Dependabot npm updates for `demo/symfony8/e2e` (REQ-GH-002)
- `psr/log` (`^1 || ^2 || ^3`) is declared as a direct requirement, since `CrawlerRobotsGroupsProvider` uses `LoggerInterface`; it was already installed through `symfony/http-kernel` (RM4-I2)

## [1.7.0] - 2026-11-13

### Added

- `AiRobotsGroupsProviderInterface`: bundle-owned, framework-free port for the AI crawler robots.txt groups, with the default `CrawlerRobotsGroupsProvider` (same rules as before). Hosts can alias the interface to replace the crawler policy (REQ-ARCH-001 rules 1 and 5).
- `SeoKitRobotsGroupsProvider` (the SeoKit bridge) implements the port too and forwards it (new optional third constructor argument `?AiRobotsGroupsProviderInterface $groups`); its output is unchanged (equivalence tests against the 1.6.1 fixtures).
- The bridge is registered only when SeoKit is installed; llms.txt, citations and the audit no longer need SeoKit at runtime. A test guards that no other class references SeoKit.
- `docs/ARCHITECTURE.md`: ports, SPI, the SeoKit bridge and a "Standard Symfony and DDD hosts" section.

### Changed

- `GenerativeSeoAuditor` takes `AiRobotsGroupsProviderInterface` instead of `SeoKitRobotsGroupsProvider` (which implements it, so existing callers keep working).
- `nowo-tech/seo-kit-bundle` stays in `require` for 1.x; 2.0 moves it to `suggest` (REQ-ARCH-001 rule 8 deferred to 2.0, see [ARCHITECTURE](ARCHITECTURE.md#seokit-bridge-optional-at-runtime-required-by-composer-until-20)).

### Tests

- Tests: kept-alive worker test `WorkerKeptAliveKernelTest` (one kernel or container, never reset, 1,200 alternating iterations, memory bound) and `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed for v1.6.1; no runtime change.

## [1.6.1] - 2026-10-30

Bundle routes are opt-in again: controllers are no longer autoconfigured, so a host's routing.controllers import does not expose them (REQ-SF-004 rule 7). See [UPGRADING](UPGRADING.md#to-161).

### Security

- **llms.txt routes registered without the route import:** on Symfony >= 7.3 the `#[Route]` attributes (plus `#[AsController]`) on `LlmsTxtController` made the autoconfigured service carry the `routing.controller` tag, so the host's default `controllers: { resource: routing.controllers }` exposed `/llms.txt`, `/.well-known/llms.txt`, `/llms-full.txt` and `/.well-known/llms-full.txt` on their default paths even when the host never imported the `nowo_generative_seo_kit` route type (ignoring the configured paths, disabled well-known/full routes and collision checks). The controller service is no longer autoconfigured and no longer carries `#[AsController]`; the routes exist only through the documented route import (REQ-SF-004 rule 7). Unauthenticated endpoints, public by design (no sensitive data), but now only exposed when the host opts in. Regression test with a kernel that only loads `routing.controllers`.

## [1.6.0] - 2026-10-27

Attribute-declared llms.txt routes (REQ-SF-004), native PHPUnit deprecation gate (REQ-SF-005), 100% coverage gate See [UPGRADING](UPGRADING.md#to-160).

### Changed

- `LlmsTxtController` declares its four routes with `#[Route]` attributes and `#[AsController]`; the `nowo_generative_seo_kit` route loader now builds the routes from those attributes and only applies the configured paths / drops disabled routes. Route names, paths, methods and the route import are unchanged (REQ-SF-004).
- PHPUnit fails on any deprecation, including Symfony's silenced `trigger_deprecation()` calls (`failOnDeprecation`, `ignoreSuppressionOfDeprecations`, `restrictDeprecations="false"`); `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` set in `phpunit.xml.dist` and the CI test jobs; `phpunit/phpunit` floor raised to `^10.5` (REQ-SF-005).
- Coverage gates at 100% PHP lines: CI `Code Coverage` job (was 75%) and `make test-coverage` (`.scripts/php-coverage-percent.sh`, override with `PHP_COVERAGE_MIN`) now exit non-zero below it (REQ-TEST-003).

## [1.5.1] - 2026-10-21

Wave-2 REQ compliance: documented public API, full release-check chain with demo smoke, demo on PHP 8.5, security threat model. See [UPGRADING](UPGRADING.md#to-151).

### Changed

- PHPDoc description on every public method of `src/` (REQ-CS-001).
- Makefile: `release-check` runs `check-open-prs` and no longer swallows demo failures; new `demo-smoke` target and `.github/workflows/demo-smoke.yml` (REQ-MAKE-002, REQ-REL-003, REQ-TEST-011).
- Demo: FrankenPHP image `1-php8.5-alpine`, `php >=8.4.1` (Symfony 8.1 floor); entrypoint waits for `vendor/` so worker mode boots on a clean checkout; PHP-version policy and smoke check documented (REQ-DEMO-010/012).
- `docs/SECURITY.md`: threat model / attack surface and logging sections (REQ-SEC-001); INSTALLATION explains why routes come from a loader (REQ-SF-004).
- `composer.json` branch-alias `1.5.x-dev`; Rector capped at 2 parallel workers (REQ-PKG-004, REQ-CS-003); `.scripts/check-no-cursor-coauthor.sh` accepts git worktrees (REQ-GIT-001).
- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README section order (Version information and Demos before Documentation), documentation list order (Roadmap last, PSR under Additional documentation), GitHub stars badge, canonical issue templates, CONTRIBUTING Cursor Agent queue settings, post-commit co-author check in RELEASE/CONTRIBUTING, TOCs, DEMO-FRANKENPHP dev/prod start and troubleshooting, demo production `Caddyfile` worker block enabled (`worker { file; watch }`), spec-driven development rewrite (user stories, scope, non-goals, REQ table, Engram), full GitHub Spec Kit manual, baseline spec (US-*, grouped FR-*, SC-*, validation) and categorized inventory (17/17).

## [1.5.0] - 2026-10-13

### Fixed

- `llms.txt`: the title and summary (runtime `LlmsHeaderRuntimeInterface` values and YAML `llms.title` / `llms.summary`) have newlines and runs of whitespace collapsed to a single space, so a multi-line value can no longer inject its own Markdown sections or links.
- `llms.txt`: the "Related → llms-full.txt" link is only emitted when the llms-full route is actually registered. When `full_path` collides with `path` / `well_known_path` the route loader skips it; the link now points to `full_well_known_path` if that route exists, or is omitted.

### Changed

- CI: the test matrix now includes PHP 8.5 (Symfony 7.4, 8.0, 8.1), matching the `php: >=8.2 <8.6` constraint.

## [1.4.1] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- Repository: `.twig-cs-fixer.cache` is now git-ignored.

### Dependencies

- `nowo-tech/seo-kit-bundle` 1.11.1 → 1.12.0 (development lock; #1).

## [1.4.0] - 2026-10-09

### Added

- `LlmsHeaderRuntimeInterface` (optional, next to `GeoRuntimeConfigInterface`): when the runtime service implements it, `llmsTitle()` / `llmsSummary()` replace the configured `llms.title` / `llms.summary` (blank keeps the YAML value), so hosts can drive them from a database admin.
- Specs: FR-GEO-011 (runtime GEO SPI) and FR-GEO-012 (runtime llms header) with code-inventory rows.

### Dependencies

- `nowo-tech/form-kit-bundle` 2.6.0 (lockfile); dev tooling `phpstan/phpstan` 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, `nowo-tech/phpstan-frankenphp` 1.2.3.

## [1.3.0] - 2026-10-07

- `GeoRuntimeConfigInterface` SPI (`isAiRobotsEnabled()`, `extraAiUserAgents()`, `llmsExtraMarkdown()`) so hosts can supply runtime GEO settings (for example from a database admin) without Doctrine in the kit.
- Default `ConfigGeoRuntimeConfig` reads the new optional `geo` YAML node (`ai_robots_enabled`, `extra_ai_user_agents`, `llms_extra_markdown`); defaults keep 1.2.x output unchanged.
- `SeoKitRobotsGroupsProvider` honours the toggle and appends extra agents (`Allow: /`, deduplicated case-insensitively against the crawler catalog).
- `LlmsTxtGenerator` renders `llmsExtraMarkdown()` after the contact line on `/llms.txt` and `/llms-full.txt`.

## [1.2.0] - 2026-10-06

- Optional llmstxt.org `llms.sections` and `llms.optional_links` on `/llms.txt` (no output change when empty).
- Opt-in `/llms-full.txt` (`llms.full_enabled`) with `## Related` pointer from the index.

## [1.1.0] - 2026-10-06

- Default crawler catalog: allow `ChatGPT-User`, `Claude-User`, `Claude-SearchBot`; disallow `Bytespider`, `anthropic-ai`.
- `citation_routes` generates llms.txt citations from named Symfony routes (`RouteCitationSourceProvider`).
- Demo: `StaticPagesCitationProvider` plus `make -C demo/symfony8 audit` / `make -C demo audit-symfony8`.
- Product roadmap: `docs/ROADMAP.md`.

## [1.0.0] - 2026-10-06

- Initial release: AI crawler policy via SeoKit `GeoRobotsGroupsProviderInterface`, `/llms.txt` + `/.well-known/llms.txt`, YAML/tagged citations, `nowo:generative-seo:audit`.
