---
name: leptosbook-guidance
description: Use when building paginated or swipeable Leptos UIs with the leptosbook crate (Folio, FolioNav, FolioTabs, use_folio_context, use_folio_lock, InstallPrompt) — carousels, onboarding flows, slide decks, swipeable dashboards.
depends-on: leptosbook
---

`leptosbook` is a Leptos `0.9` library for paginated, gesture-driven UIs. Everything
centers on `<Folio>`: it renders a `Signal<Vec<T>>` one item at a time, owns all
navigation state, and publishes it to descendants through `FolioContext`.

Import everything with `use leptosbook::prelude::*;`.

# Folio

```rust
<Folio
    items=items                       // Signal<Vec<T>>, T: Clone + Send + Sync + 'static
    render=|item: T| view! { ... }    // called only for the visible page
    threshold=60.0                    // optional: swipe distance in px (default 60)
    inject_css=true                   // optional: inject FOLIO_CSS (default true)
    on_page_change=Arc::new(|i| ...)  // optional: Arc<dyn Fn(usize) + Send + Sync>
    empty_fallback=|| view! { ... }   // optional: shown when items is empty
>
    // optional children render *below* the page slot (nav bars, footers)
    <FolioNav/>
</Folio>
```

- `items` must be a `Signal<Vec<T>>`. Wrap static data: `Signal::derive(|| STEPS.to_vec())`.
- Page turns come from touch swipe, mouse drag, horizontal wheel/trackpad, and keys
  (`ArrowRight`/`ArrowDown`/`PageDown`/Space forward; `ArrowLeft`/`ArrowUp`/`PageUp` back).
  The `.folio` element has `tabindex="0"` so it can take focus.
- Indices are clamped; turning past either end is a no-op.
- `<Folio>` needs a sized parent: its CSS uses `flex: 1; min-height: 0`, so put it in a
  flex column with a definite height (e.g. `height:100vh;display:flex;flex-direction:column`).

# Driving navigation from your own components

Any descendant of `<Folio>` can call `use_folio_context()` (it panics outside a Folio).
**Navigate by calling the closures, never by setting signals** — `current_page` is a
read-only `ReadSignal`.

```rust
#[component]
fn MyControls() -> impl IntoView {
    let ctx = use_folio_context();
    let next = ctx.go_next.clone();          // Arc<dyn Fn()>
    let jump = ctx.go_to.clone();            // Arc<dyn Fn(usize)>, clamped
    view! {
        <span>{move || format!("{} / {}", ctx.current_page.get() + 1, ctx.total_pages.get())}</span>
        <button on:click=move |_| next()>"Next"</button>
        <button on:click=move |_| jump(0)>"Start over"</button>
    }
}
```

`FolioContext` fields: `current_page: ReadSignal<usize>` (zero-based),
`total_pages: Signal<usize>`, `go_next`, `go_prev`, `go_to`,
`anim_epoch: ReadSignal<u64>` (bumps every turn), `last_dir: ReadSignal<Option<TurnDir>>`
(`TurnDir::Forward` / `TurnDir::Backward`), `locked: Signal<bool>`.

Clone the `Arc` closures before moving them into event handlers.

# FolioNav vs FolioTabs

- `<FolioNav/>` reads the context implicitly. Props: `prev_label: String`,
  `next_label: String` (default `"←"` / `"→"`) — pass `.to_string()` values.
  Buttons disable at the ends and while locked.
- `<FolioTabs>` does **not** read the context. It takes explicit
  `tabs: Vec<&'static str>`, `active: ReadSignal<usize>`,
  `on_select: Arc<dyn Fn(usize) + Send + Sync>`. Bind it to a folio yourself:

```rust
#[component]
fn StepTabs() -> impl IntoView {
    let ctx = use_folio_context();
    let go_to = ctx.go_to.clone();
    let on_select: Arc<dyn Fn(usize) + Send + Sync> = Arc::new(move |i| go_to(i));
    view! { <FolioTabs tabs=vec!["One", "Two", "Three"] active=ctx.current_page on_select/> }
}
```

# Forms inside pages: use_folio_lock

Keys and drags that start in form fields (inputs, textareas, selects, contenteditable)
already don't turn pages. To hold the folio still while something is in progress
(an open editor, an unsaved form), call `use_folio_lock(signal)` from a component
inside the Folio:

```rust
let (editing, set_editing) = signal(false);
use_folio_lock(editing);   // any `impl Into<Signal<bool>>`
```

While any lock is true, *all* turns are ignored — gestures, keys, and
`go_next`/`go_prev`/`go_to`. Locks nest and release automatically on unmount.

# Styling

- CSS ships as the `leptosbook::FOLIO_CSS` constant, injected via `leptos_meta::Style`
  when `inject_css` is true. To restyle, set `inject_css=false` and include your own
  copy of `FOLIO_CSS`, or override classes: `.folio`, `.folio-page-slot`, `.folio-page`,
  `.folio-enter-left` / `.folio-enter-right` (slide-in animations chosen from `last_dir`),
  `.folio-nav`, `.folio-nav-btn`, `.folio-nav-counter`, `.folio-tabs`, `.folio-tab`
  (`.active`), `.folio-empty`.
- There is no build step for styles; don't add one.

# InstallPrompt

`<InstallPrompt title="My App".to_string() description="...".to_string()/>` shows a PWA
"add to home screen" prompt (Chrome/Android install event, iOS instructions). Both props
are optional `String`s; `inject_css` defaults to true.

# Gestures and SwipeConfig

`resolve(dx, dy, threshold) -> Option<SwipeDir>` is the pure recognizer `<Folio>` uses:
the dominant axis wins, ties go horizontal, and the threshold is inclusive. Use it for
your own gesture surfaces.

`SwipeConfig` (`SwipeConfig::default().threshold(80.0).no_keyboard().no_mouse()`) is a
builder for your own code. **It is not accepted by `<Folio>`** — Folio only honors the
`threshold` prop, and keyboard/mouse input cannot currently be disabled on it. Do not
pass a `SwipeConfig` to `<Folio>`.

# Features and setup

- Depend on matching Leptos `0.9` versions of `leptos` and `leptos_meta`.
- Crate features `ssr` and `hydrate` are mutually exclusive; enable at most one. For a
  CSR app enable neither on leptosbook (enable `csr` on `leptos` itself).

# More

- Cookbook with recipes (carousel, onboarding, tabs/dots, forms, styling):
  https://andygauge.github.io/leptosbook/
- API docs: https://docs.rs/leptosbook
