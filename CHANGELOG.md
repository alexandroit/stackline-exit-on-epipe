# Changelog

## 1.0.4 — 2026-12-18

- Development and build dependencies moved to fixed releases: `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 3).

## 1.0.3 — 2026-11-04

- Publish patched development dependency metadata and scoped overrides for vulnerable glob matching dependencies.
- Run build and publication workflows on patched supported Node.js releases.

## 1.0.1 (2026-09-28)

- Standardize package documentation, preserve the API reference and upstream attribution, and add Stackline community links.
- Add focused npm discovery keywords and consistent repository metadata.
- Keep runtime behavior and dependency versions unchanged.
- Correct the pinned artifact-upload action commit while preserving the publish.yml workflow and Prod environment.

## 1.0.0

- Fork exit-on-epipe 1.0.1 under the `@stackline` scope; retain its Apache-2.0 license and API.
- A custom `bail` callback may return normally after handling EPIPE. The handled pipe error is no longer rethrown. Automatic stdout registration and unrelated error handling are preserved.
- Replace obsolete test dependencies with Mocha 12 and a locked, audited development install.
