# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-21

### Added

- `npm test` now checks that every question has a `Junior`, `Mid` or `Senior` tag, and that the README's Contents table and "108 questions" totals match the real number of questions per chapter, so adding a question cannot leave the README out of date.
- Chapter 16: "ES2026 at a glance", with a runnable example of `Array.fromAsync()` and of `JSON.parse` keeping every digit of a long ID.

### Fixed

- Symbols: `Symbol.for()` was described as shared within one realm. The registry is shared by all realms, which a runnable example now shows.
- Event loop: `scheduler.yield()` is no longer described as Chromium-only. Firefox supports it since version 142; Safari does not.

## [1.0.0] - 2026-12-16

### Added

- 16 chapters with 108 questions and answers, from junior to senior level: types and coercion, scope and hoisting, closures, `this`, prototypes and classes, the event loop, promises and `async`/`await`, error handling, modules, iterators and generators, `Map`/`Set`/`WeakMap`, immutability, DOM and events, performance, security, and modern features from ES2022 to ES2025.
- Answers in collapsible `<details>` blocks for self-testing.
- 94 runnable examples whose output is verified against Node.js 22.
- `scripts/check.mjs` (`npm test`): validates relative links and heading anchors, `<details>` balance, question numbering and unique titles, and runs every `js run` example to compare its real output with the documented output.
- Text licensed under CC BY 4.0; code examples and scripts under MIT.
