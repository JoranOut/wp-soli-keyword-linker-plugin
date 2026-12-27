# wp-soli-keyword-linker-plugin

Links configured keywords to pages while editing, and styles content links.

## Layout

- `wp-soli-keyword-linker-plugin.php` — header, constants, wiring, GitHub updater config.
- `inc/class-rules.php` — `Soli\KeywordLinker\Rules`. Rules live in one option, `soli_keyword_linker_rules`, as `[{id, phrases[], post_id}]`. `for_editor()` resolves URLs and drops unpublished targets.
- `inc/class-admin-page.php` — Tools → Keyword links. Save and delete go through `admin_post_*` handlers with nonces and `manage_options`.
- `inc/class-assets.php` — enqueues `build/editor.js` on `enqueue_block_editor_assets` (rules are inlined as `window.soliKeywordLinker`) and `build/links.css` on `enqueue_block_assets`, which covers the front end and the editor canvas iframe in one go.
- `src/editor.js` — subscribes to `core/block-editor`. For every paragraph, heading and list item that is **not** the selected block it applies the `core/link` format to the first whole-word, case-insensitive match of each phrase, longest phrase first. Skips text already inside a link, text carrying the `soli/keyword-nolink` format, and the post that is the link target. Keeps the last content it saw per block; when an automatic link (`class="soli-keyword-link"`) disappears while its text remains, that text gets the no-link format so it is not relinked. The format is registered with a toolbar toggle (`RichTextToolbarButton`) and renders as `<span class="soli-keyword-nolink">`.
- `src/links.scss` — the guitar string. Scoped to `p a` and `li a` inside `.wp-block-post-content`, `.entry-content` and `.editor-styles-wrapper`, excluding buttons, the theme's agenda list, breadcrumb and back links and `.soli-no-string`, any link inside a heading wherever the heading sits, and any link that contains an element other than inline formatting (`strong`, `em`, `b`, `i`, `s`, `code`, `mark`, `sub`, `sup`). That last rule, a `:not(:has(...))`, keeps the string off image links (a query loop's featured image sits in the post template's `li`) and off card-style links built from spans. Heading links are left to the theme; `editor.js` still links keywords in headings, they just do not get the string. The string is an SVG data URI as background; on hover it swaps to a copy with a SMIL `<animate>` on the path, which restarts the vibration on every hover without JavaScript. Notes are the link's `::before`/`::after` with CSS keyframes. `prefers-reduced-motion` disables both. Inside a dark ground (`$dark-grounds`) a second pair of URIs draws the string in cream. The two URIs are generated (a quadratic curve on a 100x20 viewBox, control point 0 and ±4); regenerate rather than hand-edit.

## Decisions

- Link styling is CSS-only on purpose. A JavaScript string that bends with the cursor was prototyped and rejected: it needs a pointer listener on every page and does not work in the editor canvas without extra wiring.

- Linking is done in the editor and saved into the post, not filtered at render time. What the writer sees is what is published, and links can be removed by hand.
- The selected block is never rewritten because replacing rich text under the caret moves it. Links appear when the writer leaves the block.
- No custom table. A handful of rules fits in an option.
- The link carries `class="soli-keyword-link"` and `data-type="page"`/`data-id`, matching what the core link UI writes, so the link popover recognises it as a page link.

## Testing

`npm run test:e2e`. Ports are pinned to 8912 (dev) and 8913 (tests). REST goes through `?rest_route=` because wp-env uses plain permalinks. The editor canvas is an iframe; use `page.frameLocator('iframe[name="editor-canvas"]')`.

The tests environment maps `e2e/fixtures/mu-plugins` as its mu-plugins folder: `mock-github-releases.php` answers the updater's GitHub calls (scenarios via `?soli_reset_updates=1&soli_mock_scenario=...`) and `updater-probe.php` runs the updater's hooks and returns JSON. Both stay out of the zip. `updater-hardening.spec.js` logs in over HTTP because the form-filling login helper flakes under load.
