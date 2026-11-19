# `CSSPseudoElement.selectorText` Explainer

## Problem

[`CSSPseudoElement`](https://drafts.csswg.org/css-pseudo-4/#csspseudoelement)
represents a pseudo-element in JavaScript (via `Element.pseudo()`,
`CSSPseudoElement.pseudo()`, or `event.pseudoTarget`). Currently it only exposes
`type`, which returns the bare pseudo-element name (e.g., `"::before"`,
`"::scroll-button"`, `"::view-transition-old"`).

For parameterized pseudo-elements like `::scroll-button()` and
`::view-transition-*()`, `type` alone is not enough:

1. **Disambiguation**: Given a `CSSPseudoElement` (e.g., from
   `event.pseudoTarget`), scripts cannot tell *which* scroll button or view
   transition snapshot it represents.
2. **Round-tripping**: String-based APIs—such as `element.pseudo()`,
   `getComputedStyle()`, and `element.animate()`—require the full
   `<pseudo-element-selector>` including arguments.

## Proposal

Add a readonly `selectorText` attribute to `CSSPseudoElement`
([CSS Pseudo-Elements 4 § 7.1](https://drafts.csswg.org/css-pseudo-4/#dom-csspseudoelement-selectortext),
resolved in [CSSWG #12161](https://github.com/w3c/csswg-drafts/issues/12161#issuecomment-3531224633)):

```idl
[Exposed=Window]
interface CSSPseudoElement {
  readonly attribute CSSOMString type;
  readonly attribute Element element;
  readonly attribute (Element or CSSPseudoElement) parent;
  readonly attribute CSSOMString selectorText;
  CSSPseudoElement? pseudo(CSSOMString type);
};
```

`selectorText` returns the normalized selector string for the pseudo-element,
including any functional arguments, in a form that can round-trip. `type`
continues to return only the base pseudo-element name.

| Source | `pseudo.type` | `pseudo.selectorText` |
| :--- | :--- | :--- |
| `el.pseudo("::before")` / `el.pseudo(":before")` | `"::before"` | `"::before"` |
| `el.pseudo("::scroll-button(left)")` | `"::scroll-button"` | `"::scroll-button(left)"` |
| `el.pseudo("::scroll-button( inline-start )")` | `"::scroll-button"` | `"::scroll-button(inline-start)"` |
| Browser-created scroll button (e.g., `event.pseudoTarget`) | `"::scroll-button"` | `"::scroll-button(inline-start)"` *(logical)* |
| `pair.pseudo("::view-transition-old(header)")` | `"::view-transition-old"` | `"::view-transition-old(header)"` |

### Serialization Rules

* **Standard CSSOM normalization**: Legacy single-colon syntax normalizes to
  double-colon (`":before"` → `"::before"`), and whitespace/identifiers follow
  standard CSSOM selector serialization.
* **Round-tripping**: Passing `pseudo.selectorText` back to
  `pseudo.parent.pseudo()` (or string-based APIs like `getComputedStyle()` and
  `element.animate()`) round-trips cleanly.
* **`::scroll-button()` directions** ([CSSWG #14528](https://github.com/w3c/csswg-drafts/issues/14528)):
  `::scroll-button()` accepts both physical (`left`, `right`, `up`, `down`) and
  logical (`inline-start`, `inline-end`, `block-start`, `block-end`) directions:
  * **User-created** (via `.pseudo()`): preserves the coordinate space the
    author specified, so `"left"` stays `"::scroll-button(left)"` and
    `"inline-start"` stays `"::scroll-button(inline-start)"`.
  * **Browser-created** (e.g., via `event.pseudoTarget`): uses logical
    directions (e.g., `"::scroll-button(inline-start)"`).

## Example

```js
carousel.addEventListener("click", (event) => {
  const pseudo = event.pseudoTarget;
  if (pseudo?.type !== "::scroll-button") return;

  // Browser-created scroll buttons use logical directions:
  if (pseudo.selectorText === "::scroll-button(inline-end)") {
    const opacity = getComputedStyle(pseudo.element, pseudo.selectorText).opacity;
    pseudo.element.animate([{ opacity }, { opacity: 0.5 }], {
      duration: 200,
      pseudoElement: pseudo.selectorText,
    });
  }
});

// User-created scroll buttons preserve the author's coordinate space:
carousel.pseudo("::scroll-button(left)").selectorText;         // "::scroll-button(left)"
carousel.pseudo("::scroll-button(inline-start)").selectorText; // "::scroll-button(inline-start)"
```

## Alternatives Considered

* **Include arguments in `type`**: Conflates the kind of pseudo-element with its
  arguments, forcing prefix or regex checks just to test whether an object is
  any `::scroll-button` or `::view-transition-old`.
* **Add an `argument` / `arguments` property instead**: Future parameterized
  pseudo-elements may have multi-token or structured syntaxes, and authors would
  still need to manually concatenate strings to call `.pseudo()`,
  `getComputedStyle()`, or `.animate()`. `selectorText` avoids premature syntax
  assumptions and mirrors `CSSStyleRule.selectorText`.

## References

* [CSS Pseudo-Elements Module Level 4 — `CSSPseudoElement`](https://drafts.csswg.org/css-pseudo-4/#csspseudoelement)
* [CSSWG #12161: Add a property to `CSSPseudoElement` to retrieve pseudo argument(s)](https://github.com/w3c/csswg-drafts/issues/12161)
* [CSSWG PR #13169: Define `.selectorText` for `CSSPseudoElement`](https://github.com/w3c/csswg-drafts/pull/13169)
* [CSSWG #13804: Add `::backdrop` and `::view-transitions` to `CSSPseudoElement`](https://github.com/w3c/csswg-drafts/issues/13804)
* [CSSWG #14528: `CSSPseudoElement.selectorText` parameter for `::scroll-button`](https://github.com/w3c/csswg-drafts/issues/14528)
