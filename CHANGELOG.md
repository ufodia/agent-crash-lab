# Changelog

## Unreleased

- Link the app back to the Selimoglu studio and keep one support link, in the footer.
- Give search engines and link previews an accurate title, description and share image, describe the tool in structured data, and link the page to its guide on selimoglu.org.
- Show what the tool takes, gives back and leaves to you below the app. The text is in the page itself, so it can be read without JavaScript.
- Send visitors from the old vercel.app address to the selimoglu.org one.

## Reliability fixes — 2026-11-13

- Normalize replay imports to validated trace fields so unchecked extensions cannot break export.
- Keep newer scenario/reset actions when an older file read finishes late.
- Cover the import race in the browser suite and document replay normalization.

## 1.0.0 — 2026-11-13

- Add five deterministic failure scenarios with naive and guarded policies.
- Add event playback, stepping, reset, durable effect ledgers, and invariant counts.
- Add validated JSON trace replay and export.
- Add a local TypeScript CLI and documented engine API.
- Add regression tests, reproducible dependency lockfile, and checks-only CI.
- Add English guides, local visual assets, MIT licensing, and Ufodia support links.
