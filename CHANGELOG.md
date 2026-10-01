# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-11-30

### Added

- Agent skill at `skills/leptosbook/SKILL.md`, shipped in the crate so
  [Symposium](https://symposium.dev) can install it for projects that depend on
  leptosbook.

### Changed

- Require Leptos `0.9.0-rc1` (and `leptos_meta` `0.9.0-rc1`), up from
  `0.9.0-alpha`.

## [0.2.0] - 2026-09-27

### Added

- **`use_folio_lock(when)`** — hold the surrounding `<Folio>` on its current page
  while `when` is true (e.g. while a form is open). Every page turn is ignored
  while any lock is held, including `go_next` / `go_prev` / `go_to`; `FolioNav`
  disables its buttons. Locks nest and release on unmount.
- `FolioContext::locked: Signal<bool>` to reflect the lock in custom controls.

### Fixed

- Typing in a form field inside a page no longer turns it: keys aimed at an
  `input`, `textarea`, `select` or `contenteditable` (e.g. `Space`) are left to
  the field, and drags/swipes that start in one aren't treated as page swipes.
- `Space` on a focused button or link activates it instead of turning the page.
- Keys already handled with `prevent_default()` no longer turn the page.

### Changed

- **Breaking:** `FolioContext` gained a private field, so it can no longer be
  built with a struct literal outside the crate (it is provided by `<Folio>`).

## [0.1.0] - 2026-06-06

First public release, extracted from a real-world Leptos app.

### Added

- **`<Folio>`** — paginated container with touch, mouse-drag, trackpad, and
  keyboard navigation; direction-aware slide animations; SSR and hydrate support
  via feature flags. Props: `items`, `render`, `threshold`, `inject_css`,
  `on_page_change`, `empty_fallback`, `children`.
- **`<FolioNav>`** — prev/next buttons with a `current / total` counter and
  auto-disable at the ends (`prev_label`, `next_label`).
- **`<FolioTabs>`** — tab strip driven by `active` + `on_select`, so it composes
  with a folio (via context) or any other indexed state.
- **`use_folio_context()` / `FolioContext`** — read navigation state
  (`current_page`, `total_pages`, `anim_epoch`, `last_dir`) and drive it
  (`go_next`, `go_prev`, `go_to`) from any descendant.
- **`TurnDir`** — `Forward` / `Backward`, reported via `last_dir`.
- **Gesture toolkit** — `resolve()`, `SwipeDir`, and a `SwipeConfig` builder for
  rolling your own swipeable surfaces.
- **`<InstallPrompt>`** — PWA "Add to Home Screen" prompt for iOS and
  Chrome/Android, with configurable `title`/`description` and dismissal
  remembered in `localStorage`.
- **`FOLIO_CSS` / `INSTALL_CSS`** — default stylesheets, injected automatically
  (toggle with `inject_css`).

### Documentation

- README with a quick start and a full prop reference.
- GUIDE.md with patterns, recipes, and gotchas.
- mdBook cookbook (image carousel, onboarding flow, custom navigation, tabs &
  dots, gestures, styling), deployed to GitHub Pages.
- Runnable examples: `basic-folio`, `gesture-demo`, `onboarding-tour`.

### Known limitations

- `SwipeConfig` is not yet consumed by `<Folio>` — Folio honors only `threshold`.

## Roadmap

- Wire `SwipeConfig` (keyboard/mouse toggles) into `<Folio>`.
- Carousel / wrap-around mode.
- Virtualization for very large lists.

[Unreleased]: https://github.com/AndyGauge/leptosbook/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/AndyGauge/leptosbook/releases/tag/v0.2.1
[0.2.0]: https://github.com/AndyGauge/leptosbook/releases/tag/v0.2.0
[0.1.0]: https://github.com/AndyGauge/leptosbook/releases/tag/v0.1.0
