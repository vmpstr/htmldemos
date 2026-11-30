# Focus Navigation, `Focusable`, and `beforefocus` Explainer

**Authors:** [@vmpstr](https://github.com/vmpstr), [@mshoho](https://github.com/mshoho)

## Problem

Web developers often need to inspect, intercept, or programmatically manage
focus order: for example, when building custom focus traps, roving tabindexes,
custom composite widgets, or accessibility utilities. Currently, the platform
provides no built-in way to query what item would receive focus next (as if the
user pressed `Tab` or `Shift+Tab`), forcing authors to approximate browser
focus-navigation heuristics in user space.

Focus is also not limited to regular DOM elements:
* Features like CSS carousels (`::scroll-marker`, `::scroll-button()`) introduce
  focusable pseudo-elements.
* Focus may reside inside a shadow tree or opaque boundary where only the outer
  host element is accessible to the caller's scope.

Finally, script has no way to intercept a focus change before it commits—such as
when `Tab` enters a page or widget from browser UI or another frame (where
`keydown` cannot fire in the receiving document), or when an embedded widget or
third-party script steals focus via `autofocus` or `focus()`. Workarounds like
sentinel elements or redirecting from `focus` handlers cause intermediate focus
changes and noisy assistive-technology announcements.

Script needs low-level primitives to represent a focusable target, traverse
sequential focus order, move focus with delegated user activation, and intercept
focus changes before they take effect.

## Use Cases

### 1. Focus Traps and Modal Containers

When building custom dialogs, popovers, or menus that trap focus, authors often
rely on `querySelectorAll` with a list of selectors (`a[href]`,
`button:not([disabled])`, `[tabindex]:not([tabindex="-1"])`, etc.). This
approach can miss several cases:

* Focusable CSS pseudo-elements (`::scroll-marker`, `::scroll-button()`).
* Non-DOM focus order defined by CSS `reading-flow`.
* Shadow hosts with internal focusable elements.
* Elements affected by `inert`, `content-visibility: hidden`, disabled
  `<fieldset>` ancestors, or layout state.

Generally, maintaining a `querySelectorAll` driven implementation can fall
behind as new features are implemented. With `nextFocusable()` and
`previousFocusable()` (scoped via `{ stayWithin: container }`), a focus trap can
query the browser's sequential focus order directly, and `beforefocus` lets it
intercept focus attempts targeting elements outside the dialog before they
commit.

### 2. Saving and Restoring Focus

When a dialog or menu closes, applications often restore focus to the previously
focused item. Saving `document.activeElement` loses precision when a
pseudo-element is focused, because `activeElement` only points to the
originating element. Saving `document.activeFocusable` and later calling
`focus()` on it restores focus to the exact element or pseudo-element.

### 3. Programmatic Control and Testing of Pseudo-Elements

CSS carousels introduce focusable `::scroll-marker` and `::scroll-button()`
pseudo-elements that participate in `Tab` order. Authors and testing tools need
to perform several operations on these pseudo-elements:

* Check whether a pseudo-element currently holds focus
  (`document.activeFocusable`).
* Programmatically focus a specific pseudo-element
  (`carousel.pseudo("::scroll-button(inline-end)")?.focus()`).
* Step forward or backward from a pseudo-element in focus order.

### 4. Custom Keyboard Navigation

Widgets such as toolbars, menus, and data grids often move focus to the next or
previous focusable item in response to arrow keys or custom shortcuts.
`nextFocusable()` and `previousFocusable()` let script use the browser's focus
order without reimplementing `tabindex` or `reading-flow` logic, and
`focus({ delegateUserActivation })` preserves user-activation and navigation
reason semantics for the resulting focus change.

### 5. Skip Links and Section Jumps

Helpers that move focus to the first focusable control after a non-focusable
heading can call `heading.nextFocusable()?.focus()` directly, without making the
heading itself focusable or walking the DOM tree manually.

### 6. Redirecting Incoming Focus

Components such as navigation lists, toolbars, or composite search widgets often
want incoming sequential focus to land on a preferred target (like the current
item or an inner input) rather than the first or last tab stop. With
`beforefocus`, script can cancel the default target and redirect focus directly—
even when focus enters from browser UI or an iframe—without sentinel inputs or
intermediate focus.

### 7. Preventing Unsolicited Focus and Focus Theft

Pages embedding third-party widgets or previews may need to suppress unsolicited
`autofocus` or stop a script from repeatedly calling `focus()` while the user is
editing another control. Listening for `beforefocus` lets the application cancel
unwanted focus changes before `blur` or `focus` fire.

## Proposal

We propose:
* A `Focusable` interface, `DocumentOrShadowRoot.activeFocusable`, and
  `nextFocusable()` / `previousFocusable()` (on `Document`, `Element`,
  `CSSPseudoElement`, and `Focusable`) to inspect and traverse sequential focus
  order.
* A `delegateUserActivation` option on `FocusOptions` so programmatic `focus()`
  calls can delegate user activation and carry the navigation reason.
* A cancelable `beforefocus` event (`BeforeFocusEvent`) to intercept or redirect
  focus changes before `blur` and `focus` fire.

```idl
enum FocusNavigationMode {
  "browser-default",
  "web-default"
};

dictionary FocusNavigationOptions {
  (Element or CSSPseudoElement)? stayWithin = null;
  FocusNavigationMode mode = "browser-default";
  boolean wrap = false;
};

enum FocusReason {
  "page",
  "script",
  "forward",
  "backward",
  "ui"
};

partial dictionary FocusOptions {
  FocusReason delegateUserActivation;
};

[Exposed=Window]
interface Focusable {
  // Construct a Focusable from an Element or CSSPseudoElement.
  constructor((Element or CSSPseudoElement) target);

  // The shadow host (or container) when focus is inside a shadow scope;
  // otherwise null.
  readonly attribute Element? shadowHost;

  // The focusable Element, or the originating Element when a pseudo-element
  // is focused (null if only `shadowHost` is exposed).
  readonly attribute Element? target;

  // The focusable CSSPseudoElement, if the focus is on a pseudo-element.
  // Otherwise, null.
  readonly attribute CSSPseudoElement? pseudoElement;

  // Move focus to this target (whether an Element, pseudo-element, or host).
  undefined focus(optional FocusOptions options = {});

  // Sequential focus navigation starting from this Focusable.
  Focusable? nextFocusable(optional FocusNavigationOptions options = {});
  Focusable? previousFocusable(optional FocusNavigationOptions options = {});
};

partial interface mixin DocumentOrShadowRoot {
  readonly attribute Focusable? activeFocusable;
};

partial interface Document {
  Focusable? nextFocusable(optional FocusNavigationOptions options = {});
  Focusable? previousFocusable(optional FocusNavigationOptions options = {});
};

// Convenience enhancements to avoid requiring creating a new Focusable.
partial interface Element {
  Focusable? nextFocusable(optional FocusNavigationOptions options = {});
  Focusable? previousFocusable(optional FocusNavigationOptions options = {});
};

partial interface CSSPseudoElement {
  undefined focus(optional FocusOptions options = {});
  Focusable? nextFocusable(optional FocusNavigationOptions options = {});
  Focusable? previousFocusable(optional FocusNavigationOptions options = {});
};

[Exposed=Window]
interface BeforeFocusEvent : UIEvent {
  constructor(DOMString type, optional BeforeFocusEventInit eventInitDict = {});
  readonly attribute FocusReason reason;
};

dictionary BeforeFocusEventInit : UIEventInit {
  FocusReason reason = "script";
};
```

### Converting Between `Element`, `CSSPseudoElement`, and `Focusable`

`Document`, `Element`, and `CSSPseudoElement` expose `nextFocusable()` and
`previousFocusable()` directly, and `CSSPseudoElement` also exposes `focus()`
for parity with `HTMLElement.focus()`.

In addition, `Focusable` provides `focus()`, `nextFocusable()`, and
`previousFocusable()` directly on the descriptor object:

* **Why `Focusable` in addition to `Element` and `CSSPseudoElement`?** A focus
  target may be a regular `Element`, a `CSSPseudoElement` (which also has an
  originating `target` `Element`), or an item inside a shadow tree (represented
  by its `shadowHost`). `Focusable` provides a single unified type for all of
  these cases, and putting `focus()`, `nextFocusable()`, and
  `previousFocusable()` directly on `Focusable` lets authors traverse and move
  focus without branching on what kind of item is focused.
* **How to obtain a `Focusable`?**
  1. **From active focus**: `document.activeFocusable`.
  2. **By construction**: `new Focusable(element)` or
     `new Focusable(pseudoElement)`.
  3. **By traversal**: calling `nextFocusable()` or `previousFocusable()` on
     `Document` or any `Element`, `CSSPseudoElement`, or `Focusable`.

### `document.activeFocusable`

Today, `document.activeElement` always returns an `Element`. When a focusable
pseudo-element holds focus, `document.activeElement` points to its originating
`Element` for backwards compatibility.

`document.activeFocusable` returns a `Focusable` describing the currently
focused item:
* **Regular element focused**: `target` is the focused `Element`,
  `pseudoElement` is `null`, and `shadowHost` is `null`.
* **Pseudo-element focused**: `target` is the originating `Element`,
  `pseudoElement` is the focused `CSSPseudoElement`, and `shadowHost` is `null`.
* **Focus inside a shadow tree (or slotted into one)**: `shadowHost` is the
  outermost shadow host `Element` in the caller's scope, while `target` is
  `null` and `pseudoElement` is `null`.
* **No focus within the document**: `activeFocusable` is null when the document
  doesn't have any focused item within it.

### Navigation Options (`FocusNavigationOptions`)

Both `nextFocusable()` and `previousFocusable()` accept an optional
`FocusNavigationOptions` dictionary with three options:

* **`stayWithin` (`Element` or `CSSPseudoElement`, default `null`)**:
  Constrains focus navigation to the **inclusive** subtree rooted at
  `stayWithin`:
  * When `stayWithin` is an `Element`, the subtree includes `stayWithin` itself,
    any pseudo-elements originating on `stayWithin`, and all descendant elements
    (along with their pseudo-elements and shadow trees).
  * When `stayWithin` is a `CSSPseudoElement`, the subtree includes `stayWithin`
    itself and any nested sub-pseudo-elements within it (for example,
    `::scroll-marker` items inside a `::scroll-marker-group`).
  * If advancing to the next or previous focusable item would fall outside of
    `stayWithin`'s inclusive subtree (when `wrap` is `false`), or if the
    starting position itself is outside that subtree, the method returns `null`
    rather than leaving the subtree.

Consider the following DOM:
```html
<button id="before">Before</button>
<div id="dialog" tabindex="0">
  <button id="save">Save</button>
  <button id="cancel">Cancel</button>
</div>
<button id="after">After</button>
```

Calling `nextFocusable({ stayWithin: dialog })` repeatedly starting from
`dialog` visits `#save` and `#cancel`, and then returns `null` instead of moving
to `#after`. Symmetrically, calling `previousFocusable({ stayWithin: dialog })`
from `#save` returns `dialog` (because `stayWithin` is inclusive and `#dialog`
has `tabindex="0"`), and calling `previousFocusable({ stayWithin: dialog })` on
`dialog` returns `null` instead of moving to `#before`.

* **`mode` (`FocusNavigationMode`, default `"browser-default"`)**: Dictates
  which focusable items are included in the sequential focus order when browser
  or platform defaults differ from the HTML specification:
  * **`"browser-default"`**: Follows the browser's active sequential focus
    order, matching what pressing `Tab` or `Shift+Tab` visits under current
    browser and OS settings. Some browsers elide certain elements from their
    default focus order—for example, WebKit supports two focus orders, where the
    browser default on macOS skips links (`<a href>`) and certain controls
    unless full keyboard access is enabled (or `Option+Tab` is used). This mode
    is suited for focus traps and `Tab` interceptors that must match the user's
    native `Tab` behavior.
  * **`"web-default"`**: Follows the sequential focus order defined by the HTML
    and CSS specifications, returning all sequentially focusable elements and
    pseudo-elements without eliding items based on browser- or OS-specific `Tab`
    filtering (corresponding to WebKit's spec-based / `Option+Tab` focus order).
    This mode is suited for custom keyboard navigation (such as arrow-key
    toolbars), skip links, and automated testing that expect consistent
    focusable targets across browsers and platforms.

Consider a form with an inline link in a browser whose `"browser-default"` focus
order elides links:
```html
<form id="login">
  <input id="user" type="text">
  <a id="forgot" href="/reset">Forgot password?</a>
  <input id="pass" type="password">
</form>
```

Starting from `user`:
* `user.nextFocusable({ mode: "browser-default" })` elides `<a#forgot>` and
  returns `<input#pass>`.
* `user.nextFocusable({ mode: "web-default" })` returns `<a#forgot>`, and
  calling `nextFocusable({ mode: "web-default" })` on that result returns
  `<input#pass>`.

* **`wrap` (`boolean`, default `false`)**: Controls boundary behavior when
  stepping past the last or first focusable item in scope:
  * When `false`, stepping past the boundary returns `null`.
  * When `true`, `nextFocusable()` wraps around to the first focusable item and
    `previousFocusable()` wraps around to the last focusable item within
    `stayWithin` (or within the document if `stayWithin` is `null`). Still
    returns `null` if no focusable item exists in scope or if the starting
    position is outside `stayWithin`.

In the `#dialog` example above, calling
`dialog.previousFocusable({ stayWithin: dialog, wrap: true })` wraps to
`#cancel`, and calling `cancel.nextFocusable({ stayWithin: dialog, wrap: true })`
wraps to `#dialog`.

### Delegating User Activation in `focus()`

`FocusOptions` gains an optional `FocusReason delegateUserActivation` member
(omitted by default), shared by `HTMLOrSVGElement.focus()`,
`CSSPseudoElement.focus()`, and `Focusable.focus()`.

When `delegateUserActivation` is set to a user-initiated `FocusReason`
(`"forward"`, `"backward"`, or `"ui"`) by an eligible caller, the call delegates
user activation to the focus operation and carries that `reason` into the
resulting `beforefocus` event. This lets programmatic navigation (for example,
`next.focus({ delegateUserActivation: "forward" })`) perform activation-gated
focus moves—such as redirecting focus into the document when arriving from
browser UI—while preserving the original navigation reason for downstream
`beforefocus` listeners:

* **Eligible callers**: Activation and reason are delegated when the calling
  document has transient user activation (e.g., in a `keydown` handler) or is
  synchronously handling a browser-generated navigational `beforefocus` event
  (`reason` `"forward"` or `"backward"`, including when tabbing in from the URL
  bar or from a parent frame into a child iframe).
* **Scoped lifetime and fallback**: The navigational `beforefocus` permission
  belongs only to synchronous handling of that event. Ordinary `blur`/`focus`
  callbacks, nested DOM callbacks (such as custom-element reactions), and
  continuations after `await` do not inherit it. Outside an eligible context—or
  when `delegateUserActivation` is omitted or set to `"script"` or `"page"`—no
  activation is delegated and `BeforeFocusEvent.reason` remains `"script"`.

### Focus Navigation Behavior and Caveats

* **Sequential focus order**: `nextFocusable()` and `previousFocusable()` follow
  sequential focus navigation order (`Tab` / `Shift+Tab`, including `tabindex`
  ordering and CSS `reading-flow`) starting from the receiver (`Document`,
  `Element`, `CSSPseudoElement`, or `Focusable`), even if the receiver is not
  currently focused or is not focusable itself (such as
  `document.documentElement`). When called on `Document`, traversal starts from
  the currently focused item, or—if nothing is focused—from the browser's
  retained [sequential focus navigation starting point][sfn-start] (e.g., after
  blur, element removal, or clicking non-focusable text). Elements that do not
  participate in sequential focus navigation (such as those with `tabindex="-1"`,
  `disabled`, `inert`, or `display: none`, as well as elements elided by
  `mode: "browser-default"`) are skipped. This follows
  [Sequential Focus Navigation][sfn] and [reading-flow][reading-flow].

[sfn]:
https://html.spec.whatwg.org/multipage/interaction.html#sequential-focus-navigation
[sfn-start]:
https://html.spec.whatwg.org/multipage/interaction.html#sequential-focus-navigation-starting-point
[reading-flow]: https://drafts.csswg.org/css-display-4/#reading-flow

Consider the following DOM:
```html
<div id="container">
  <button id="default">Default</button>
  <button id="neg" tabindex="-1">Skipped</button>
  <button id="second" tabindex="2">Second</button>
  <button id="disabled" disabled>Disabled</button>
  <button id="first" tabindex="1">First</button>
</div>
```

Here is the chain of `Focusable`s as would be returned by repeated calls to
`nextFocusable()` starting from `document.documentElement`:
```
Focusable { shadowHost: null, target: <button#first>, pseudoElement: null }
  |
  v
Focusable { shadowHost: null, target: <button#second>, pseudoElement: null }
  |
  v
Focusable { shadowHost: null, target: <button#default>, pseudoElement: null }
  |
  v
null
```

Similarly, CSS `reading-flow` can reorder focus navigation:
```html
<div style="display: flex; reading-flow: flex-visual">
  <button id="one" style="order: 3">One</button>
  <button id="two" style="order: 1">Two</button>
  <button id="three" style="order: 2">Three</button>
</div>
```

Here is the chain of `Focusable`s as would be returned by repeated calls to
`nextFocusable()` starting from `document.documentElement`:
```
Focusable { shadowHost: null, target: <button#two>, pseudoElement: null }
  |
  v
Focusable { shadowHost: null, target: <button#three>, pseudoElement: null }
  |
  v
Focusable { shadowHost: null, target: <button#one>, pseudoElement: null }
  |
  v
null
```

* **Focusable pseudo-elements**: Focusable pseudo-elements (such as
  `::scroll-button()` and `::scroll-marker` on CSS carousels) are visited in the
  same order as `Tab` and `Shift+Tab`. When a pseudo-element is visited,
  `target` is set to its originating `Element` and `pseudoElement` is set to the
  `CSSPseudoElement`.

Consider a CSS carousel with scroll buttons and a scroll marker group:
```html
<style>
  #carousel {
    overflow: auto;
    scroll-marker-group: before;
  }
  #carousel::scroll-button(inline-start) { content: "<"; }
  #carousel::scroll-button(inline-end) { content: ">"; }
  .slide::scroll-marker { content: ""; }
</style>

<div id="carousel">
  <div id="slide-1" class="slide">
    <a id="slide-link" href="#">Link</a>
  </div>
</div>
```

Here is the chain of `Focusable`s as would be returned by repeated calls to
`nextFocusable({ mode: "web-default" })` starting from
`document.documentElement`:
```
Focusable {
  shadowHost: null,
  target: <div#slide-1>,
  pseudoElement: <div#slide-1>::scroll-marker
}
  |
  v
Focusable {
  shadowHost: null,
  target: <div#carousel>,
  pseudoElement: <div#carousel>::scroll-button(inline-start)
}
  |
  v
Focusable {
  shadowHost: null,
  target: <div#carousel>,
  pseudoElement: <div#carousel>::scroll-button(inline-end)
}
  |
  v
Focusable {
  shadowHost: null,
  target: <a#slide-link>,
  pseudoElement: null
}
  |
  v
null
```

* **Shadow trees and slotted light DOM as a single entry**: When traversing
  across a shadow host, the shadow tree and any light DOM slotted into it are
  treated as a single entry in the `nextFocusable()` / `previousFocusable()`
  chain, assuming there is anything focusable inside:
  * Stepping onto the shadow host yields
    `{ shadowHost: host, target: null, pseudoElement: null }`.
  * Calling `nextFocusable()` on that `Focusable` advances past the entire
    shadow tree (and its slotted light DOM) to the next focusable item after the
    shadow host, rather than repeatedly returning the same shadow host.
  * If nothing inside the shadow tree or its slotted light DOM is focusable (and
    the host itself is not focusable), the shadow host is skipped.

Consider a shadow host with internal focusable elements and a slotted light DOM
link:
```html
<button id="before">Before</button>
<my-widget>
  #shadow-root
    <button id="inner-1">Inner 1</button>
    <slot></slot>
    <button id="inner-2">Inner 2</button>
  <a id="slotted" href="#">Slotted</a>
</my-widget>
<button id="after">After</button>
```

Here is the chain of `Focusable`s as would be returned by repeated calls to
`nextFocusable()` starting from `document.documentElement`:
```
Focusable { shadowHost: null, target: <button#before>, pseudoElement: null }
  |
  v
Focusable { shadowHost: <my-widget>, target: null, pseudoElement: null }
  |
  v
Focusable { shadowHost: null, target: <button#after>, pseudoElement: null }
  |
  v
null
```

* **Boundary return value**: When `wrap` is `false` (default), `nextFocusable()`
  returns `null` past the last focusable item in the document (or `stayWithin`
  subtree), and `previousFocusable()` returns `null` before the first. When
  `wrap` is `true`, traversal wraps to the opposite end of that scope.
* **Snapshot of current page state**: Because moving focus (or running script in
  between steps) can mutate the DOM or trigger style changes (e.g.,
  `:focus-within` revealing new elements, or `focus` event listeners modifying
  attributes), the returned `Focusable` is only guaranteed to be valid **as of
  the current state of the page** when the function is called.

### The `beforefocus` Event

`beforefocus` (`BeforeFocusEvent`) fires when the browser *intends* to move
focus, before the focus change commits:

```
beforefocus (target, cancelable) -> blur (previous) -> focus (target)
```

Unlike `focus`—which fires only after focus has already moved, cannot be
canceled, and has already triggered component listeners, `:focus`/`:focus-within`
changes, and assistive-technology announcements—`beforefocus` lets listeners
inspect the request and call `preventDefault()` before any of those side effects
occur. Because it intercepts focus intent directly, `preventDefault()` covers
cases that `keydown` or `focus` handlers cannot cleanly stop or redirect:
sequential entry from browser UI or another frame, `autofocus`, programmatic
`focus()`, and pointer or assistive-technology focus requests.

* **Event characteristics**: Browser-generated `beforefocus` events have
  `bubbles: true`, `cancelable: true`, and `composed: true` (crossing shadow
  boundaries with normal `Event.target` retargeting, and `pseudoTarget` when a
  pseudo-element is targeted). Calling `preventDefault()` synchronously stops
  the focus change so neither `blur` nor `focus` fires and focus stays
  unchanged. Browsers guard against infinite redirection loops.
* **User activation on entry**: Tabbing into a page from the URL bar (or other
  browser UI), or from a parent frame into a child iframe, counts as user
  activation for the receiving document during the resulting navigational
  `beforefocus` event (`"forward"` or `"backward"`). A synchronous listener can
  consume that activation—for instance, via
  `focus({ delegateUserActivation: event.reason })`—to redirect focus to its
  intended target.
* **Registration**: Listeners are attached with
  `addEventListener("beforefocus", ...)`. There is no `onbeforefocus` IDL
  attribute or inline event handler content attribute.
* **The `reason` property**: Indicates why focus is moving, per individual
  request:

  | Value | Triggered By |
  | --- | --- |
  | `"page"` | Browser-initiated focus (e.g., `autofocus`) |
  | `"script"` | Programmatic `focus()` (without delegated user activation) |
  | `"forward"` | Forward sequential navigation (`Tab`, or `focus({ delegateUserActivation: "forward" })`) |
  | `"backward"` | Backward sequential navigation (`Shift+Tab`, or `focus({ delegateUserActivation: "backward" })`) |
  | `"ui"` | Direct user interaction (click, tap, targeted AT selection, or `focus({ delegateUserActivation: "ui" })`) |

### Accessibility and Privacy

`BeforeFocusEvent.reason` describes the focus operation, never the input device
or assistive technology (in keeping with the TAG principle against exposing AT
use):

* **Sequential AT navigation** maps to `"forward"` or `"backward"`.
* **Targeted AT navigation** (e.g., selecting a control via a screen reader's
  virtual cursor or element list) maps to `"ui"`; sequential-entry hooks should
  not override an explicitly chosen destination.
* **Virtual-cursor movement** alone does not move DOM focus and does not
  dispatch `beforefocus`.

Making AT-initiated DOM focus changes cancelable on the same basis as keyboard
and pointer focus lets authors avoid sentinel-element hacks and redundant AT
announcements. Authors remain responsible for preserving keyboard access and
escape paths (No Keyboard Trap) and avoiding blanket cancellation by `reason`.

## Examples

### Advancing focus from the current position

```js
// Starts from active focus, or the browser's retained sequential starting point
// if nothing is currently focused.
document.nextFocusable()?.focus({ delegateUserActivation: "forward" });
```

### Focusing a specific pseudo-element directly

```js
carousel.pseudo("::scroll-button(inline-end)")?.focus();
```

### Saving and restoring focus (including pseudo-elements)

```js
const previouslyFocused = document.activeFocusable;

openModalDialog();
// ... later, when the modal closes:
previouslyFocused?.focus();
```

### Wrapping focus inside a custom container (Focus Trap)

```js
function handleTabInContainer(event, container) {
  if (event.key !== "Tab") return;

  const options = { stayWithin: container, wrap: true };
  const current = document.activeFocusable ?? container;
  const next = event.shiftKey
    ? current.previousFocusable(options)
    : current.nextFocusable(options);

  if (next) {
    event.preventDefault();
    next.focus({
      delegateUserActivation: event.shiftKey ? "backward" : "forward"
    });
  }
}
```

With `beforefocus`, a modal dialog can also intercept focus attempts targeting
elements outside the dialog (including entry from browser UI) before they
commit:

```js
document.addEventListener("beforefocus", (event) => {
  if (!dialogIsOpen || dialog.contains(event.target)) return;

  event.preventDefault();
  const focusIsInside =
    document.hasFocus() && dialog.contains(document.activeElement);
  const isSequential =
    event.reason === "forward" || event.reason === "backward";
  if (focusIsInside && !isSequential) return;

  const options = { stayWithin: dialog, wrap: true };
  const start = focusIsInside ? document.activeFocusable : dialog;
  const target = event.reason === "backward"
    ? start?.previousFocusable(options)
    : start?.nextFocusable(options);
  target?.focus({
    delegateUserActivation: isSequential ? event.reason : "forward"
  });
}, { capture: true });
```

### Custom arrow-key navigation within a toolbar

Using `stayWithin` together with `mode: "web-default"` and `wrap: true` keeps
arrow keys cycling within the toolbar and visits every focusable button or link
even in browsers whose default `Tab` order elides links or buttons:

```js
function handleToolbarArrowKey(event, toolbar) {
  if (event.key !== "ArrowRight" && event.key !== "ArrowLeft") return;

  const options = { stayWithin: toolbar, mode: "web-default", wrap: true };
  const direction = event.key === "ArrowRight" ? "forward" : "backward";
  const current = document.activeFocusable;
  const next = direction === "forward"
    ? current?.nextFocusable(options)
    : current?.previousFocusable(options);

  if (next) {
    event.preventDefault();
    next.focus({ delegateUserActivation: direction });
  }
}
```

To make backward `Shift+Tab` entry into the toolbar land on the first control
instead of the last (including when entering from browser UI or an iframe):

```js
toolbar.addEventListener("beforefocus", (event) => {
  if (
    event.reason !== "backward" ||
    (document.hasFocus() && toolbar.contains(document.activeElement))
  ) {
    return;
  }
  const first = toolbar.nextFocusable({ stayWithin: toolbar });
  if (first) {
    event.preventDefault();
    first.focus({ delegateUserActivation: "forward" });
  }
});
```

### Directing incoming focus to a navigation list's current item

Even when `Tab` enters from browser UI or another frame, `beforefocus` redirects
entry directly to the active link without sentinel elements or intermediate
focus:

```js
list.addEventListener("beforefocus", (event) => {
  const currentLink = list.querySelector('a[aria-current="page"]');
  if (
    (event.reason === "forward" || event.reason === "backward") &&
    (!document.hasFocus() || !list.contains(document.activeElement)) &&
    currentLink &&
    event.target !== currentLink
  ) {
    event.preventDefault();
    currentLink.focus({ delegateUserActivation: event.reason });
  }
});
```

### Redirecting container focus to an inner control

```js
searchForm.addEventListener("beforefocus", (event) => {
  if (event.target !== searchForm) return;
  event.preventDefault();
  searchInput.focus();
});
```

### Preventing unsolicited autofocus and focus theft

```js
// Suppress autofocus inside a passive preview panel while allowing Tab/click:
previewPanel.addEventListener("beforefocus", (event) => {
  if (event.reason === "page") {
    event.preventDefault();
  }
});

// Block repeated script focus() calls from a third-party widget while the user
// is editing an input:
document.addEventListener("beforefocus", (event) => {
  if (
    thirdPartyWidget.contains(event.target) &&
    event.reason === "script" &&
    document.hasFocus() &&
    document.activeElement === messageInput
  ) {
    event.preventDefault();
  }
}, { capture: true });
```

### Collecting all focusable items on the page

Starting from `document.documentElement` and advancing until `nextFocusable()`
returns `null` yields all currently focusable items in tab order (with each
focusable shadow host represented as a single entry):

```js
function getAllFocusables(options = {}) {
  const focusables = [];
  let curr = document.documentElement.nextFocusable(options);
  while (curr) {
    focusables.push(curr);
    curr = curr.nextFocusable(options);
  }
  return focusables;
}
```

## Opt-in Shadow Tree Inspection and Traversal

> **Note:** This section describes an optional extension for exposing focusable
> items inside known `ShadowRoot`s. The rest of the proposal above remains
> useful on its own even without this extension.

By default, a shadow host (including its shadow tree and slotted light DOM) is
treated as a single entry with `shadowHost` set and `target: null`. Following
the example of `Element.prototype.getHTML({ shadowRoots })`, if a set of
`ShadowRoot`s is provided when constructing a `Focusable`, we can expose the
focusable elements inside those shadow trees alongside the shadow host.

### Discussions: Focus Within Custom Elements

The existing `Focusable` constructor gains an optional `shadowRoots` parameter,
and a new constructor accepts an existing `Focusable` and `shadowRoots`:

```idl
partial interface Focusable {
  constructor((Element or CSSPseudoElement) target,
              optional sequence<ShadowRoot> shadowRoots = []);

  constructor(Focusable focusable,
              optional sequence<ShadowRoot> shadowRoots = []);
};
```

### Behavior with `shadowRoots`

* **Exposing `target` alongside `shadowHost`**: When a shadow host's
  `ShadowRoot` is included in `shadowRoots`, focusable items inside that shadow
  tree (or slotted into it) populate `target` (and `pseudoElement`, if
  applicable) alongside `shadowHost`.
* **Constructing from an existing `Focusable`**:
  `new Focusable(focusable, shadowRoots)` creates a new `Focusable` with the
  given `shadowRoots` replacing any previous set (_perhaps we want to append to
  the set?_):
  * If the initial `Focusable` was a shadow host with `target: null` that
    originated from a specific inner focus target (such as
    `document.activeFocusable` when an element inside that shadow root is
    focused), providing the matching `ShadowRoot` populates `target`.
  * If the initial `Focusable` was obtained by stepping onto a shadow host as a
    single entry during traversal (so it does not refer to a specific inner
    element), or if the inner target is inside a nested `ShadowRoot` that was
    not provided, `target` may be `null`.
* **Traversal**: `nextFocusable()` and `previousFocusable()` propagate the
  receiver's `shadowRoots` to the returned `Focusable` and step through the
  focusable items inside those shadow roots instead of treating the host as a
  single entry.

_Issue: is document.activeFocusable always shadowRoot-free?_

Using the same `<my-widget>` DOM from earlier, here is the chain of `Focusable`s
as would be returned by repeated calls to
`nextFocusable({ mode: "web-default" })` starting from
`new Focusable(document.documentElement, [myWidget.shadowRoot])`:
```
Focusable {
  shadowHost: null,
  target: <button#before>,
  pseudoElement: null
}
  |
  v
Focusable {
  shadowHost: <my-widget>,
  target: <button#inner-1>,
  pseudoElement: null
}
  |
  v
Focusable {
  shadowHost: <my-widget>,
  target: <a#slotted>,
  pseudoElement: null
}
  |
  v
Focusable {
  shadowHost: <my-widget>,
  target: <button#inner-2>,
  pseudoElement: null
}
  |
  v
Focusable {
  shadowHost: null,
  target: <button#after>,
  pseudoElement: null
}
  |
  v
null
```

### Shadow Root Examples

#### Inspecting active focus inside a known shadow root

```js
// Without shadowRoots, activeFocusable only exposes the shadowHost:
const active = document.activeFocusable;
// active.shadowHost === myWidget, active.target === null

// Providing the ShadowRoot populates target alongside shadowHost:
const detailed = new Focusable(active, [myWidget.shadowRoot]);
// detailed.shadowHost === myWidget, detailed.target === innerButton
```

#### Traversing focusable items across known shadow roots

```js
function getAllFocusablesWithShadowRoots(shadowRoots, options = {}) {
  const focusables = [];
  const root = new Focusable(document.documentElement, shadowRoots);
  let curr = root.nextFocusable(options);
  while (curr) {
    focusables.push(curr);
    curr = curr.nextFocusable(options);
  }
  return focusables;
}
```

## Discussions

### Tabbing Out of the Document (Boundary Sentinels)

With `nextFocusable()` and `previousFocusable()` returning `null` past the last
or before the first focusable item, script cannot programmatically tab *out* of
the document (for example, when a custom widget like a single-tab-stop toolbar
at the end of a page intercepts `Tab` and wants focus to move into browser UI or
back to an embedding frame).

One approach is to include two opaque document-boundary sentinel `Focusable`
values flanking the document's sequential focus order (before `null` at each
end):

```
null <- before-document sentinel <-> first focusable <-> ... <-> last focusable <-> after-document sentinel -> null
```

* Stepping forward past the last focusable returns the **after-document
  sentinel**; calling `nextFocusable()` on it returns `null` (and
  `previousFocusable()` returns the last focusable).
* Symmetrically, stepping backward before the first focusable returns the
  **before-document sentinel**; calling `previousFocusable()` on it returns
  `null` (and `nextFocusable()` returns the first focusable).
* Calling `focus()` on a sentinel with delegated user activation (e.g.,
  `afterSentinel.focus({ delegateUserActivation: "forward" })` or
  `beforeSentinel.focus({ delegateUserActivation: "backward" })`) moves focus
  out of the document—as if the user pressed `Tab` on the last focusable or
  `Shift+Tab` on the first—into browser chrome or the parent frame, without
  exposing anything outside the document.
* Without user activation, calling `focus()` on a sentinel has no effect.

Open details for this design:
* **Representation**: How sentinels are distinguished on `Focusable` (e.g.,
  `target: null`, `shadowHost: null`, `pseudoElement: null` alongside a boundary
  indicator) so authors iterating focusables can recognize them easily.
* **Interaction with options**: Whether sentinels are omitted when `stayWithin`
  is set or `wrap: true`, and whether `nextFocusable()` / `previousFocusable()`
  should include them by default or behind an option.

## Things Considered

### Cross-origin iframes (OOPIFs) and traversal

We considered allowing sequential focus traversal to inspect cross-origin
iframes (for example, skipping empty iframes, entering an iframe at its first or
last focusable control, or exiting an iframe to a parent document or browser
chrome). We left this out of the proposal for now:

* **Information leak**: Exposing whether an out-of-process cross-origin iframe
  contains any sequentially focusable elements leaks cross-origin DOM/state
  information to the embedding document.
* **Synchronous API shape**: Inspecting an out-of-process iframe cannot be done
  synchronously, and specific targets outside the document cannot be exposed as
  `Focusable`s in the caller's scope (see
  [Tabbing Out of the Document](#tabbing-out-of-the-document-boundary-sentinels)
  for opaque boundary sentinels).

### Cross-origin `beforefocus` interception and per-frame opt-in

An earlier design also allowed `beforefocus` to fire on ancestor `<iframe>`
elements when a nested cross-origin iframe attempted to take focus (e.g., to
block focus theft from uncontrolled third-party embeds), gated by a per-document
opt-in (`<meta name="focus-navigation" content="beforefocus">`) so child
processes would only coordinate with opted-in ancestors.

Supporting cancelable cross-origin `beforefocus` requires asynchronous
cross-process handoffs before focus commits—bringing `Promise`-based settlement,
superseding rules for stale in-flight requests, and opt-in lifecycle management.
Leaving cross-origin coordination out keeps `beforefocus` and `focus()`
synchronous, avoids requiring a `<meta>` opt-in, and keeps the core surface
minimal; cross-origin focus-theft mitigation could be revisited independently
as a future extension.

## Alternatives Considered

### Returning the full list of focusable elements

We considered providing an API that directly returns the complete list of
focusable items (e.g., `document.getFocusables()`). We decided against this for
two main reasons:

1. **Performance**: Computing focusability requires layout and style checks
   across the entire DOM tree. Many use cases only need the immediately adjacent
   focusable item; computing the full list upfront does unnecessary work on
   large pages.
2. **Staleness**: Because focusing an item can change styles and DOM structure,
   a precomputed list can immediately become stale as the page is traversed.

By exposing `nextFocusable()` and `previousFocusable()` as primitives,
single-step lookups remain fast, and developers who genuinely need the full list
can trivially construct it in user space (as shown in the example above).

### Returning a shadow host repeatedly for each internal focusable item

We considered having `nextFocusable()` step through every focusable item inside
an unexposed shadow tree while redacting each one to
`{ shadowHost: host, target: null }`. We rejected this approach for two reasons:
1. Calling `nextFocusable()` in a loop would return
   `{ shadowHost: host, target: null }` multiple times in a row (once per
   internal focusable item), producing duplicate entries with no new
   information, other than leaking the number of focusables within the shadow
   host.
2. Slotted light DOM elements are interleaved with shadow tree elements in focus
   order; exposing slotted elements while redacting shadow elements would cause
   `nextFocusable()` to alternate between light DOM targets and
   `{ shadowHost: host, target: null }`.

Treating the shadow tree (and its slotted light DOM) as a single entry by
default avoids both issues.

### Combined `document.advanceFocus()` method

An earlier proposal combined traversal and focusing into a single
`document.advanceFocus(options)` method returning a `Promise`. Splitting query
(`nextFocusable()` / `previousFocusable()`) from focusing
(`focus({ delegateUserActivation })`) lets authors inspect targets—including
focusable pseudo-elements and shadow hosts—before deciding whether to move
focus, and reuses the existing `focus()` methods across `Element`,
`CSSPseudoElement`, and `Focusable`.
