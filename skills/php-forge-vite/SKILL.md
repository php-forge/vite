---
name: php-forge-vite
description: Use when resolving Vite development-server or build-manifest assets with php-forge/vite and rendering them as HTML tags, including entrypoints, asset base URLs, custom tag attributes and a CSP nonce. Not for installing or configuring Vite and JavaScript tooling, writing a Content-Security-Policy, or wiring the debugger collector and panel.
license: BSD-3-Clause
---

# Use php-forge/vite

## Resolve the package

Inspect the installed package path, actual source and Composer metadata before choosing APIs. The current PHP constraint
is `>=8.3`. A lockfile or branch alias alone does not prove the installed files match it. Use local guides at that
revision; if a guide is excluded from the archive, consult the matching repository revision, not unverified current
documentation. Installing this skill does not install dependencies or authorize mutations.

## Package contracts

Select DevelopmentConfiguration for a dev server and ProductionConfiguration for an existing build manifest.
`Vite::resolve()` returns an AssetCollection; HtmlRenderer produces markup separately. The consuming application owns
Vite and JavaScript dependencies. Do not invent a manifest or treat a dev URL as a successful production build.

Inspect entrypoint normalization, import/preload ordering and safe URL/path validation. `clearManifestCache()` drops a
production loader cache and is a no-op for development configuration. Preserve CSP nonce/configuration contracts from
the installed renderer and its guide at that revision. Optional PSR-14 AssetsResolved dispatch does not activate
debugging by itself. Test a real fixture manifest, missing entrypoint and rendered tags independently.

## Preserve package contracts

These behaviors are intended. Do not "fix" them in the package or work around them in the application.

- Emission order is fixed, not manifest order. Production yields stylesheets, then module scripts, then `modulepreload`
  hints; `modulePreload: false` drops the hints. Development yields inline modules from `inlineModuleProviders`, then
  `@vite/client` unless `includeViteClient` is `false`, then one module script per entrypoint.
- Entrypoints are trimmed, lose their leading `/` and are deduplicated. A backslash or a control character throws
  `InvalidEntrypointException`; write `resources/js/app.js`, never a Windows path. `Vite::create()` accepts an empty
  default list, and `resolve()` then throws `InvalidEntrypointException` unless the call supplies an entrypoint.
- A missing manifest key throws `EntrypointNotFoundException`. A key that exists without `isEntry`, such as a shared or
  dynamic chunk, throws `InvalidManifestException`; it is not a missing entrypoint.
- `manifestPath` must be absolute. `assetBaseUrl` may be empty, relative or absolute HTTP(S); a protocol-relative value
  such as `//cdn.example.com`, a query or a fragment throws `ConfigurationException`. `devServerUrl` must be an absolute
  HTTP(S) URL.
- Asset value objects reject empty, protocol-relative and non-HTTP(S) URLs with `ConfigurationException`.
  `AssetCollection` is immutable and deduplicates per asset type by URL or inline source; `append()` and `prepend()`
  return new collections.
- The manifest cache is keyed by path and invalidated by the file's stat fingerprint (inode, size, mtime and ctime), so
  a rebuilt manifest is normally read again on its own. A rewrite that leaves all four unchanged, such as an
  equal-length in-place write within the same second, is not detected; `clearManifestCache()` covers that case.
- `HtmlRenderer` throws `HtmlRenderingException` for the attributes it owns (`href`, `nonce`, `rel`, `src`, `type`), for
  `style`, for any name starting with `on`, and for a name repeated in another letter case. `true` renders a valueless
  attribute, or the value `"true"` on a `data-*` or `aria-*` name; `false` and `null` omit it. Set the nonce only
  through `HtmlRenderOptions::withNonce()`, which accepts a base64 or base64url value.
- Inline module source is emitted as written. Only a `</script` sequence is neutralized; the source is not escaped or
  sanitized, so never interpolate untrusted input into an `InlineModule`.

## Out of scope

`PHPForge\Vite\Debug\ViteCollector` and `VitePanel` belong to the debugger integration. Follow the package's
`docs/debugging.md` at the installed revision for their registration instead of inferring it from this skill.

## Verify the task

Run the relevant existing package checks and independent assertions for the selected operation. Read `composer.json`
scripts before executing them: fixers, installers and cleanup commands can mutate files. Use isolated synthetic inputs
for side-effecting behavior. Report the PHP version and missing dependencies. Distinguish native skill discovery,
activation, generated snippets and executed functional results; none substitutes for the others.
