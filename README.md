<!-- markdownlint-disable MD041 -->
<p align="center">
    <a href="https://github.com/php-forge/vite" target="_blank">
      <img src="https://avatars.githubusercontent.com/u/103309199?s=400&u=ca3561c692f53ed7eb290d3bb226a2828741606f&v=4" width="30%" alt="PHP Forge">
    </a>
    <h1 align="center">Vite</h1>
    <br>
</p>
<!-- markdownlint-enable MD041 -->

<p align="center">
    <a href="https://github.com/php-forge/vite/actions/workflows/build.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/php-forge/vite/build.yml?style=for-the-badge&label=PHPUnit&logo=github" alt="PHPUnit">
    </a>
    <a href="https://codecov.io/github/php-forge/vite" target="_blank">
        <img src="https://img.shields.io/codecov/c/github/php-forge/vite.svg?style=for-the-badge&logo=codecov&logoColor=white&label=Coverage" alt="Coverage">
    </a>
    <a href="https://dashboard.stryker-mutator.io/reports/github.com/php-forge/vite/main" target="_blank">
        <img src="https://img.shields.io/endpoint?style=for-the-badge&url=https%3A%2F%2Fbadge-api.stryker-mutator.io%2Fgithub.com%2Fphp-forge%2Fvite%2Fmain" alt="Mutation Testing">
    </a>
    <a href="https://github.com/php-forge/vite/actions/workflows/static.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/php-forge/vite/static.yml?style=for-the-badge&label=PHPStan&logo=github" alt="PHPStan">
    </a>
    <a href="https://github.com/php-forge/vite/actions/workflows/ecs.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/php-forge/vite/ecs.yml?style=for-the-badge&label=ECS&logo=github" alt="Easy Coding Standard">
    </a>
</p>

<p align="center">
    <strong>A framework-agnostic PHP integration for resolving Vite development and production assets.</strong>
</p>

## Features

<picture>
    <source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/php-forge/vite/main/docs/svgs/features.svg">
    <img src="https://raw.githubusercontent.com/php-forge/vite/main/docs/svgs/features-mobile.svg" alt="Feature overview" style="width: 100%;">
</picture>

## Quick start

### Installation

Install the package with Composer:

```bash
composer require php-forge/vite:^0.5
```

The consuming application owns Vite and every JavaScript dependency. Production resolution needs Vite's build manifest;
the [Installation Guide](https://github.com/php-forge/vite/blob/main/docs/installation.md) covers the `vite.config.js`
settings and the resulting manifest path.

### Usage

A storefront with two Vite entrypoints: `resources/js/app.js` drives the shop and `resources/js/admin.js` drives the
back office. Each one has its own stylesheet, both import a shared `vendor` chunk, and `vite build` publishes them to a
CDN.

```php
use PHPForge\Vite\Configuration\DevelopmentConfiguration;
use PHPForge\Vite\Configuration\ProductionConfiguration;
use PHPForge\Vite\Html\HtmlRenderer;
use PHPForge\Vite\Html\HtmlRenderOptions;
use PHPForge\Vite\Vite;

// One immutable configuration, chosen once at the composition root.
$vite = Vite::create(
    $isDevelopment
        // Tags point at the dev server and include @vite/client for hot module replacement.
        ? DevelopmentConfiguration::create(devServerUrl: 'http://localhost:5173')
        // Tags come from the build manifest; nothing is requested from Vite at runtime.
        : ProductionConfiguration::create(
            manifestPath: __DIR__ . '/public/build/.vite/manifest.json',
            assetBaseUrl: 'https://cdn.example.com/build',
        ),
    // Rendered by every page that does not ask for another entrypoint.
    entrypoints: ['resources/js/app.js'],
);

// One nonce per response: the Content-Security-Policy header and every rendered tag carry the same value.
$nonce = base64_encode(random_bytes(18));

header("Content-Security-Policy: script-src 'nonce-{$nonce}' 'strict-dynamic'; object-src 'none'; base-uri 'none'");

$options = HtmlRenderOptions::create()
    ->withNonce($nonce)
    ->withModuleScriptAttributes(['crossorigin' => true])
    ->withStylesheetAttributes(['media' => 'screen']);

echo HtmlRenderer::create()->render($vite->resolve(), $options);
```

In production the layout receives the stylesheet, the entry script and a preload hint for the shared chunk, always in
that order (nonce shortened):

```html
<link href="https://cdn.example.com/build/assets/app-7a3b90.css" rel="stylesheet" media="screen" nonce="q83v...">
<script type="module" src="https://cdn.example.com/build/assets/app-4f1c2a.js" nonce="q83v..." crossorigin>
</script>
<link href="https://cdn.example.com/build/assets/vendor-9d2e71.js" rel="modulepreload" nonce="q83v...">
```

The same instance serves every page, and the resolved assets stay usable without the renderer:

```php
use PHPForge\Vite\Asset\ModuleScript;
use PHPForge\Vite\Exception\EntrypointNotFoundException;

// The back office renders its own entrypoint instead of the default one.
$admin = $vite->resolve('resources/js/admin.js');

// A page that needs both: stylesheets first, then scripts, and the shared chunk is preloaded once.
$dashboard = $vite->resolve(['resources/js/app.js', 'resources/js/admin.js']);

// Skip the renderer: the neutral assets can feed headers, templates or another asset system.
foreach ($dashboard->stylesheets() as $stylesheet) {
    header("Link: <{$stylesheet->url}>; rel=preload; as=style", false);
}

// Collections are immutable: append() returns a new one and leaves $admin untouched.
$withReport = $admin->append(new ModuleScript('https://cdn.example.com/build/assets/report-1b2c3d.js'));

try {
    $checkout = $vite->resolve('resources/js/checkout.js');
} catch (EntrypointNotFoundException $exception) {
    // Production only: the manifest has no such entry, so the build is stale or the file was renamed.
    // The dev server is not consulted, and development resolves any well-formed path.
}
```

A shared or dynamic chunk is not an entrypoint and is rejected as one; the
[Manifest Guide](https://github.com/php-forge/vite/blob/main/docs/manifest.md) explains the difference. The
[Configuration Guide](https://github.com/php-forge/vite/blob/main/docs/configuration.md) lists every option, the
[Security and CSP Guide](https://github.com/php-forge/vite/blob/main/docs/content-security-policy.md) covers the nonce
and the attribute policy, and the [Usage Examples](https://github.com/php-forge/vite/blob/main/docs/examples.md) show
the Yii2 and Yii3 wiring and an application-provided development preamble.

## Debugger integration

`Vite::resolve()` emits `AssetsResolved` through an optional PSR-14 dispatcher. The asset resolution path never imports
a debug contract or calls a collector, so installing the package does not activate a debugger and a call without a
dispatcher emits no events. The collector and panel that do implement those contracts live apart, in
`PHPForge\Vite\Debug`, owned by this package.

See [Debugger integration](https://github.com/php-forge/vite/blob/main/docs/debugging.md) for the Yii2 and Yii3 wiring.
It remains an unreleased prototype.

<details>
<summary>Yii2</summary>
<picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/yii2-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/yii2-light.png">
    <img src="docs/images/yii2-light.png" alt="Vite panel in Yii2">
</picture>
</details>

<details>
<summary>Yii3</summary>
<picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/yii3-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/yii3-light.png">
    <img src="docs/images/yii3-light.png" alt="Vite panel in Yii3">
</picture>
</details>

## Documentation

Practical guides for resolving Vite assets in PHP, rendering them and running the development checks.

- 📚 [Installation guide](https://github.com/php-forge/vite/blob/main/docs/installation.md)
- ⚙️ [Configuration reference](https://github.com/php-forge/vite/blob/main/docs/configuration.md)
- 🗂️ [Manifest resolution](https://github.com/php-forge/vite/blob/main/docs/manifest.md)
- 💡 [Usage examples](https://github.com/php-forge/vite/blob/main/docs/examples.md)
- 🛡️ [Security and CSP](https://github.com/php-forge/vite/blob/main/docs/content-security-policy.md)
- 🐞 [Debugger integration](https://github.com/php-forge/vite/blob/main/docs/debugging.md)
- 🧪 [Testing guide](https://github.com/php-forge/vite/blob/main/docs/testing.md)

## AI assistance

AI agents: read the [documentation index](https://yii2-framework.github.io/docs/llms.txt) and fetch the Markdown version
of a page by appending `index.md` to its URL. The
[AI agents guide](https://github.com/yii2-framework/docs/blob/main/src/content/docs/project/ai-agents.md) covers skill
installation, client setup and verification.

- 🤖 [`php-forge-vite` skill](https://github.com/php-forge/vite/blob/main/docs/agents.md): choosing the
  development-server or build-manifest configuration, entrypoint and URL validation, the emitted asset order, and HTML
  rendering with custom attributes and a CSP nonce.

See the [repository guides](#documentation), the [skill source](skills/php-forge-vite/SKILL.md), the source PHPDoc and
the [changelog](CHANGELOG.md).

## Package information

[![PHP](https://img.shields.io/badge/%3E%3D8.3-777BB4.svg?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/releases/8.3/en.php)
[![Latest Stable Version](https://img.shields.io/packagist/v/php-forge/vite.svg?style=for-the-badge&logo=packagist&logoColor=white&label=Stable)](https://packagist.org/packages/php-forge/vite)
[![Total Downloads](https://img.shields.io/packagist/dt/php-forge/vite.svg?style=for-the-badge&logo=composer&logoColor=white&label=Downloads)](https://packagist.org/packages/php-forge/vite)

## Code quality

[![PHPStan Level Max](https://img.shields.io/badge/PHPStan-Level%20Max-4F5D95.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/php-forge/vite/actions/workflows/static.yml)
[![Quality](https://img.shields.io/github/actions/workflow/status/php-forge/vite/quality.yml?style=for-the-badge&label=Quality&logo=github)](https://github.com/php-forge/vite/actions/workflows/quality.yml)
[![StyleCI](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fgithub.styleci.io%2Frepos%2F1342863441%2Fshield%3Fbranch%3Dmain&query=%2F%2F*%5Blocal-name%28%29%3D%27text%27%5D%5B2%5D&label=StyleCI&style=for-the-badge&logo=github&logoColor=white&color=4F5D95)](https://github.styleci.io/repos/1342863441?branch=main)

## Security

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/php-forge/vite/badge?style=for-the-badge)](https://scorecard.dev/viewer/?uri=github.com/php-forge/vite)
[![Zizmor](https://img.shields.io/github/actions/workflow/status/php-forge/vite/security.yml?style=for-the-badge&label=Zizmor&logo=github)](https://github.com/php-forge/vite/actions/workflows/security.yml)

## Built with AI

[![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757.svg?style=for-the-badge&logo=claude&logoColor=white)](https://claude.com/claude-code)
[![Built with Codex](https://img.shields.io/badge/Built%20with-Codex-10A37F.svg?style=for-the-badge&logo=openaigym&logoColor=white)](https://openai.com/codex)
[![Reviewed by CodeRabbit](https://img.shields.io/badge/Reviewed%20by-CodeRabbit-FF570A.svg?style=for-the-badge&logo=coderabbit&logoColor=white)](https://www.coderabbit.ai)

## Social networks

[![Follow on X](https://img.shields.io/badge/-Follow%20on%20X-1DA1F2.svg?style=for-the-badge&logo=x&logoColor=white&labelColor=000000)](https://x.com/Terabytesoftw)

## License

[![License](https://img.shields.io/badge/License-BSD--3--Clause-brightgreen.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=555555)](LICENSE)
