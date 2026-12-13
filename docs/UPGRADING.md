# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 2.0.1](#to-201)
- [To 2.0.0](#to-200)
- [To 1.7.1](#to-171)
- [To 1.7.0](#to-170)
- [To 1.6.1](#to-161)
- [To 1.6.0](#to-160)
- [To 1.5.1](#to-151)
- [To 1.5.0](#to-150)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
- [To 1.3.0](#to-130)
- [To 1.2.0](#to-120)
- [Supported lines](#supported-lines)
- [To 1.1.0](#to-110)
- [To 1.0.0](#to-100)

## Unreleased

## To 2.0.1

From **2.0.0**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

## To 2.0.0

From **1.7.1**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

From **1.7.x** (major version: Composer needs `-W` to cross it):

```bash
composer require nowo-tech/generative-seo-kit-bundle:^2.0 -W
```

If your app uses SeoKit (`SeoKitBundle` in `config/bundles.php`, `type: nowo_seo_kit` routes), run
`composer require nowo-tech/seo-kit-bundle` first, or in the same command.

2.0 contains only changes that 1.x announced through deprecation notices: an application that runs the last 1.x minor
without deprecation notices from this bundle upgrades without code changes. After 2.0.0 is released, the 1.x line
receives security fixes for 6 months: fixes rated Moderate and above are backported to the last 1.x minor; Low ones are
fixed in 2.x only.

**Before you upgrade.** 1.x raised no runtime deprecation notice. The only announced change is the 1.7.0 item
"Prepare for 2.0": "2.0 moves `nowo-tech/seo-kit-bundle` from `require` to `suggest`. If your app uses SeoKit
(`SeoKitBundle` in `config/bundles.php`, `type: nowo_seo_kit` routes), require it directly now:
`composer require nowo-tech/seo-kit-bundle`."

**Default changes.** None.

**Removed.** Nothing: no class, service, configuration key, route or template is removed.

**Composer moves.**

| Package | 1.x | 2.0 | What it enables |
|---------|-----|-----|-----------------|
| `nowo-tech/seo-kit-bundle` | `require` `^1.11` | `suggest`; `conflict` `<1.11` | The SeoKit bridge (`SeoKitRobotsGroupsProvider`): AI crawler groups in SeoKit's `robots.txt` |

Without SeoKit, llms.txt, the citation index, the runtime config port, the robots groups port
(`AiRobotsGroupsProviderInterface`) and `nowo:generative-seo:audit` work as before; the bridge service is not
registered. A host that removed SeoKit but still lists `SeoKitBundle` in `config/bundles.php` or imports its routes
fails to boot with a class-not-found error: require SeoKit, or remove those lines.

**1.x support.** 1.x receives security fixes for 6 months after 2.0.0 (Moderate and above, backported to the last 1.x
minor). See [SECURITY](SECURITY.md#supported-versions).

## To 1.7.1

From **1.7.0**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

## To 1.7.0

From **1.6.1**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

To the next minor (1.7.0): no action needed; output and services are unchanged when SeoKit is installed.

- New port `Nowo\GenerativeSeoKitBundle\Service\AiRobotsGroupsProviderInterface` (default `CrawlerRobotsGroupsProvider`). Alias it to your own service to replace the AI crawler policy; the audit and the SeoKit bridge follow.
- `GenerativeSeoAuditor::__construct()` now takes the port; passing a `SeoKitRobotsGroupsProvider` still works.
- **Prepare for 2.0:** 2.0 moves `nowo-tech/seo-kit-bundle` from `require` to `suggest`. If your app uses SeoKit (`SeoKitBundle` in `config/bundles.php`, `type: nowo_seo_kit` routes), require it directly now: `composer require nowo-tech/seo-kit-bundle`.

## To 1.6.1

From **1.6.0**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

From **1.6.0**: no action needed if you import the `nowo_generative_seo_kit` route type (see [INSTALLATION](INSTALLATION.md)). If you relied on `/llms.txt` appearing through the default `routing.controllers` import without that route type, add the import explicitly.

## To 1.6.0

From **1.5.1**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

## To 1.5.1

From **1.5.0**:

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

## To 1.5.0

From **1.4.1** — single-line llms.txt title/summary; Related link only for a registered full route; PHP 8.5 in CI.

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

No configuration changes. `llms.txt` output can differ in two cases: a multi-line `llms.title` / `llms.summary` (YAML or runtime) is now rendered on one line, and the "Related" link to llms-full.txt disappears when `full_path` collides with `path` / `well_known_path` (that route was never registered, so the link was a 404) unless `full_well_known_path` provides the route.

## To 1.4.1

From **1.4.0** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.4.0

From **1.3.0** — additive, no breaking changes.

```bash
composer update nowo-tech/generative-seo-kit-bundle
```

- New optional `LlmsHeaderRuntimeInterface` (`llmsTitle(): ?string`, `llmsSummary(): ?string`). If the service behind your `GeoRuntimeConfigInterface` alias implements it, non-blank values replace `llms.title` / `llms.summary` in `/llms.txt` and `/llms-full.txt`. Without it, output is unchanged. See [USAGE.md](USAGE.md#runtime-geo-settings-spi).

## To 1.3.0

Additive. `GeoRuntimeConfigInterface` is aliased to `ConfigGeoRuntimeConfig` (optional `geo` YAML node), so existing apps need no change. To drive the toggle, extra User-agents, or extra llms Markdown from your own storage, implement the interface and override the alias:

```yaml
services:
    App\Seo\SiteGeoRuntimeConfig: ~
    Nowo\GenerativeSeoKitBundle\Service\GeoRuntimeConfigInterface: '@App\Seo\SiteGeoRuntimeConfig'
```

Behaviour notes: when `isAiRobotsEnabled()` is false the kit contributes no AI groups to SeoKit `robots.txt` (previously it was only controllable via `robots_bridge`). If your host already has a custom `GeoRobotsGroupsProviderInterface` that emits the same extra agents, remove the duplicate or let the kit own them. The `SeoKitRobotsGroupsProvider` / `LlmsTxtGenerator` constructors gained an optional trailing `?GeoRuntimeConfigInterface` argument.

## To 1.2.0

Optional `llms.sections` / `llms.optional_links` / `llms.full_*` are additive. Existing `/llms.txt` body is unchanged until you set those keys. Enabling `full_enabled` adds `/llms-full.txt` and a `## Related` block on the index.

## Supported lines

| Bundle | PHP | Symfony | SeoKit |
|--------|-----|---------|--------|
| 2.x | >= 8.2, < 8.6 | 7.4 / 8.x | optional (suggest; ^1.11 when installed) |
| 1.4.x | >= 8.2, < 8.6 | 7.4 / 8.x | ^1.11 |
| 1.3.x | >= 8.2, < 8.6 | 7.4 / 8.x | ^1.11 |
| 1.2.x | >= 8.2, < 8.6 | 7.4 / 8.x | ^1.11 |
| 1.1.x | >= 8.2, < 8.6 | 7.4 / 8.x | ^1.11 |
| 1.0.x | >= 8.2, < 8.6 | 7.4 / 8.x | ^1.11 |

Dropping a major Symfony line will be documented here before the next minor/major of this bundle.

## To 1.1.0

Default `nowo_generative_seo_kit.crawlers` includes additional inference (`ChatGPT-User`, `Claude-User`, `Claude-SearchBot`) and training-oriented (`Bytespider`, `anthropic-ai`) groups. To restore the 1.0.0 list, set `crawlers` explicitly to GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot (allow `/`) and Google-Extended, Applebot-Extended, CCBot (disallow `/`).

Named-route citations: add `citation_routes` (see [CONFIGURATION.md](CONFIGURATION.md)). Duplicate URLs against `citations` are skipped.

## To 1.0.0

Initial public API. Require SeoKit `^1.11` and import routes:

```yaml
nowo_generative_seo_kit:
    resource: .
    type: nowo_generative_seo_kit
```

No migration from SeoKit YAML: keep `nowo_seo_kit` as-is. Move AI User-agent lists from `nowo_seo_kit.robots.groups` into `nowo_generative_seo_kit.crawlers` if you previously configured GPTBot there, to avoid duplicate groups.
