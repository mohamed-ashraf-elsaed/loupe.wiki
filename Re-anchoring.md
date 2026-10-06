# Re-anchoring

A *pin* is the numbered marker Loupe places on the element a comment is about. Loupe stores a multi-signal fingerprint of that element, called the *anchor*, so the pin can find its element again after a redeploy rewrites the markup. The widget resolves the anchor when the page loads, and again whenever the element it found is removed from the page. An element that stays in the page keeps its pin, even if its content changes.

This page explains how that works. The canonical write-up is the [Re-anchoring section of ARCHITECTURE.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/ARCHITECTURE.md#re-anchoring-the-crown-jewel), and the implementation is `packages/sdk/src/fingerprint.ts`.

## What the anchor records

When you save a comment on an element, the SDK records these fields (source: `captureAnchor`, `packages/sdk/src/fingerprint.ts:14`):

| Field | Content |
|---|---|
| `tag` | The lowercase tag name. |
| `cssPath` | A CSS path rooted at the nearest element, the target itself included, that has a stable `id` or a `data-testid`, for example `[data-testid="card"] > div:nth-of-type(2)` or `#totals > span:nth-of-type(1)`. When no such element exists, the path is rooted at `body`. |
| `xpath` | An absolute positional XPath, a path such as `/html/body/div[2]/span[1]` that names each element by its tag and its position among siblings. |
| `testid` | `data-testid`, `data-test`, or a stable `id`. This is the strongest signal. |
| `text` | Normalized text content, up to 120 characters. |
| `attrs` | `role`, `aria-label`, `name`, `type`, `alt`, `href`, `placeholder` and `title`, each up to 200 characters. |
| `nthOfType` | Position among siblings with the same tag. |
| `rect`, `viewport` | The element's document position and size, and the viewport size, at capture time. |

An `id` counts as stable only if it looks hand-written. Loupe ignores an `id` that is longer than 40 characters, starts with `ember`, `react`, `radix`, `headlessui` or `:r`, or contains `:`, because frameworks generate those.

## How a pin finds its element again

Each step gives a candidate element a *score* from 0 to 1. A higher score means a closer match. The resolver (source: `resolveAnchor`, `packages/sdk/src/fingerprint.ts:41`) tries three tiers in order. They have existed since 0.1.0.

```mermaid
flowchart TD
  A["Resolve the anchor"] --> B{"unique testid or id?"}
  B -- yes --> B1["score 0.98, return"]
  B -- no --> C{"cssPath starts with<br/>[data-testid= or #,<br/>one match, same tag?"}
  C -- yes --> C1["score 0.90, return<br/>(survives changed text)"]
  C -- no --> D["weighted scan of candidates"]
  D --> E{"best score ≥ 0.5?"}
  E -- yes --> E1["pin to the best element"]
  E -- no --> E2["detach the pin, show 'moved'"]
```

1. **Unique test id or id (score 0.98).** If exactly one visible element carries the stored test id or id, Loupe uses it at once.
2. **Stable-ancestor CSS path (score 0.9).** If the stored CSS path begins with `[data-testid=` or `#`, matches exactly one element, and that element has the same tag, Loupe uses it. This tier survives *content* changes: a revenue figure that went from `$482k` to `$482,109` still resolves, because its position under a `data-testid` parent did not change.
3. **Weighted scan.** Otherwise Loupe collects candidates: the element the stored CSS path selects, the element the XPath selects, and every element with the same tag. These are always included. It then adds elements whose text matches the stored text, and stops adding text matches once it has more than 4,000 candidates. It scores each candidate with the weights below and divides by the sum of the weights it counted. This tier handles *structural* changes, such as an element that moved or a wrapper that changed tag.

| Signal | Weight | Counted | Scores 1 when |
|---|---|---|---|
| Text | 0.34 | Only when the anchor has text | The text is identical. Scores 0.5 when one text contains the other. |
| Attributes | 0.22 | Only when the anchor has attributes | Every stored attribute matches. Partial matches score the matching fraction. |
| Test id | 0.22 | Only when the anchor has a test id | The candidate's test id or stable id equals the stored one. |
| CSS path | 0.2 | Always | The candidate is the element the stored CSS path still selects. Every other candidate scores 0. |
| Tag | 0.12 | Always | The tag is the same. |
| Position | 0.1 | Always | The candidate's center is where the stored center was. The score falls with distance, relative to the viewport diagonal. |

The XPath match gives no credit of its own. It only adds its element to the candidates.

Loupe skips its own widget, `body`, `html`, and, in browsers that support `checkVisibility`, elements that are not rendered. A hidden duplicate therefore never wins over the visible element. The visibility check was added in 0.11.1.

## When nothing matches

If the best score is below 0.5, Loupe does not guess, and the pin detaches. In the *Comments list*, the list of threads in the Loupe panel, the comment shows a **moved** badge whose tooltip reads "element moved or removed". A resolved comment shows **resolved** instead.

The widget re-runs placement on scroll, on resize, after DOM mutations (debounced by 120 ms), and every 800 ms as a safety net for animated or late-loading layouts.

## Region anchoring

A *region comment* covers a rectangle you drag with the Region or Record tool (see [Features](Features)) rather than one element. Since 0.11.1, Loupe anchors a region to the nearest element, walking up from the one under the region's center and starting with that element, that covers at least 60% of the region. Elements with a zero-size box are skipped. `body` and `html` never qualify, so a region that no smaller element covers is saved as page-level. The Region and Record tools use the same rule.

The region also stores its rectangle as fractions of that anchor element (source: `RegionRect.rel`, `packages/shared/src/index.ts:218`). After a responsive reflow, Loupe places the region again from those fractions. It falls back to the stored document coordinates when the anchor is gone, when no fractions were stored, or when the stored fractions put the region well outside its anchor, as regions saved before 0.11.1 often do. A region placed from document coordinates is marked **moved**, unless it was saved as page-level.

## See it on the demo

The demo page has a **⟳ Simulate redeploy** button. It re-orders the KPI cards and re-renders them as new DOM nodes with changed markup, while each card keeps its `data-testid`.

Prerequisite: the local server is running. See [Getting Started](Getting-Started).

1. Open http://localhost:8787/demo/ in your browser.

   You should see the demo page with the Loupe launcher button in the corner.

   ![The demo page before a simulated redeploy, with numbered pins on the KPI cards](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/before-redeploy.png)

2. Leave a comment on a KPI card with the Inspect tool (see [Features](Features)).

   You should see a numbered pin on the card.

3. Click **⟳ Simulate redeploy**.

   The button changes to **✓ Redeployed (reload to reset)**, the cards change order, and each pin stays on its card.

   ![The same demo page after the simulated redeploy: the cards are re-ordered and each pin is on its original element](https://raw.githubusercontent.com/mohamed-ashraf-elsaed/loupe/main/docs/after-redeploy.png)

4. Reload the page to restore the original markup.

## Make your pages easy to re-anchor

Give the elements people comment on a `data-testid`. That puts them in the first tier, where a single lookup resolves the pin regardless of text or layout changes:

```html
<div class="card" data-testid="revenue-card">
  <div class="k">Total revenue</div>
  <div class="v">$482,109</div>
</div>
```

A `data-test` attribute on the element itself also works for the first tier. Avoid generated ids as your only hook; Loupe ignores them.

## Related pages

- [Architecture](Architecture): how the packages fit together.
- [Features](Features): the Inspect, Region and Record tools.
- [Re-anchoring in ARCHITECTURE.md](https://github.com/mohamed-ashraf-elsaed/loupe/blob/main/docs/ARCHITECTURE.md#re-anchoring-the-crown-jewel): the canonical reference, with source line numbers.
