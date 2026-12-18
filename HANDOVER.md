# Developer Handover — Share & Rights Dialogs

This prototype is a **design reference**, not a production integration. It demonstrates
the intended UI, states, and interactions for two access-management dialogs so they can
be rebuilt / wired up in the real WebCube application.

- **Live prototype:** https://morgado-ser.github.io/share-dialog/ (auto-deploys on push to `main`)
- **Repo:** https://github.com/Morgado-SER/share-dialog
- **Stack:** Vue 3 (`<script setup>` SFCs), Vite, plain CSS with design tokens. No state manager, no router, no runtime deps beyond Vue.

> ⚠️ All search results and permissions are **mock data**. See [Integration checklist](#4-integration-checklist) for what needs a real backend.

---

## 1. The two dialogs

Both share the same search-and-invite core; they differ in what you can do after adding people.

### Share (`ShareDialog.vue`) — simple
Invite people to an item. It comes in two versions, each its own tab in the prototype: **Share (internal)** and **Share (internal & external)**, chosen with the `audience` prop. For now they differ only in the subtitle ("Share this with internal recipients." / "…with internal and external recipients."); each tab keeps its own dialog state. Width **488px** (fluid below that — see [Responsive behaviour](#6-responsive-behaviour)).

- Type in the search field → results list with an **Add** button per row.
- Already-added people still appear in results, labelled **"Already added"** (no Add).
- The **"Shared with"** list shows each recipient; hovering a row reveals a **trash icon** to remove them.
- No permission controls — the intent is purely to grant access.

### Rights (`RightsDialog.vue`) — advanced
Invite people **and** manage granular permissions. Width **488px**, expands to **1048px** —
or splits into two tabbed views when there isn't room for that, see
[Responsive behaviour](#6-responsive-behaviour).

- Each recipient has a **permission dropdown**: `Read/display`, `Write/modify`, `Full access`, `Custom`.
  Picking a preset fills that recipient's permission table from a template (`Custom` opens the table to edit freely).
- **Show permissions view** (footer link) expands the dialog to reveal the **permissions table**
  (columns: Name / Allow / Deny / Delegate), with sortable columns and truncation tooltips.
  The link toggles to **Hide permissions view** to collapse.
- The link is **disabled until at least one recipient exists**; hovering it while disabled shows a tooltip
  ("Please add recipients to get access to the permissions view").
- Recipients get **checkboxes** in advanced mode. Selecting **multiple** recipients shows their
  **combined** permissions and edits apply to all of them at once. Each cell is three-state so the
  combination is visible — blue (all have it), grey (some have it), empty (none) — see
  [Combine semantics](#combine-semantics).
- Deselecting everyone shows the table's **empty state** ("No recipients selected").

---

## 2. Component API

| Component | Purpose |
| --- | --- |
| `ShareDialog.vue` | Simple Share dialog |
| `RightsDialog.vue` | Advanced Rights dialog |
| `DsChip.vue` | Design system `Chips` (webCube, xs) — both `Has stroke?` variants |
| `PermissionsPanel.vue` | The permissions table (used by Rights) |
| `ShareItem.vue` | One recipient / search-result row (shared by both dialogs) |
| `AvatarItem.vue` | Avatar for person / group / unit / role |
| `RadioButton.vue` | Radio control (currently unused in the dialogs; kept for the component set) |
| `icons/*` | Inline SVG icon components |


### `ShareDialog` / `RightsDialog`
```
Props:
  itemName: String   // name shown in the title
  audience: String   // (ShareDialog only) 'internal' | 'internal-external' (default)

Events:
  close               // ✕ button
  cancel              // Cancel button
  done                // Done button  — hook this up to persist the share
  add(result)         // a recipient was added
  advanced-options    // (RightsDialog only) advanced mode toggled
```

### `ShareItem`
```
Props:
  type: 'Secondary' | 'Tertiary'      // Secondary = search result, Tertiary = shared-with row
  name, subText, tag, permission: String
  avatarType, avatarSrc: String
  selected:  Boolean   // advanced-mode checkbox checked (Rights)
  added:     Boolean   // already in the shared list → shows "Already added" / permission control
  advanced:  Boolean   // Rights advanced mode → show selection checkbox
  permissionControl: Boolean = true   // false → hide the permission dropdown (Share)
  deletable: Boolean = false          // true → show trash icon on row hover (Share)
  hideAction: Boolean = false         // suppress the action slot entirely
  subTextFocusable: Boolean = true    // a11y: a truncated subText may take focus so a keyboard
                                      // user can reveal it. Pass false inside a role="option",
                                      // which must not contain focusable descendants.

Events:
  select              // checkbox / row clicked (Rights advanced)
  add                 // Add button
  update:permission   // permission dropdown changed (value is the new level)
  remove              // removed via dropdown "Remove" (Rights) or trash icon (Share)
```
`ShareItem` is deliberately generic — the two dialogs configure it via props. The permission
dropdown lists `['Read/display', 'Write/modify', 'Full access', 'Custom']`.

### `DsChip`
```
Props:
  stroke: Bool    // DS `Has stroke?` — true draws the 1px WebCube/30 edge
  as:     String  // 'span' (default) | 'button' | 'li'

Slots:
  left            // 16px icon slot before the label
  default         // the label
  right           // 16px icon slot after the label
```
A port of `Chips`, webCube variant, size **xs** — 24px tall, 6px radius, WebCube/10 fill,
12px label in WebCube Primary with 0.24px tracking. Used by the selection strip in
`PermissionsPanel` (as an `li`, with the remove × in the right slot; the × button is a 16px square with 2px corners that fills WebCube/20 on hover). `SuggestionChip` is
**not** a `DsChip` — by design decision it keeps the original flat gray chip (`#f0f0f0`,
no border), in both Share and Rights. `DsChip` still supports `as="button"` if that changes.

Two translation notes, both from Figma drawing strokes *inside* the frame:

- **`stroke` costs no height.** The xs chip is 24 × 68 with or without the stroke
  (nodes 10330:16550 and 10339:2046), so the stroked variant drops its padding from 4px to
  3px to keep the box at 24px. Don't "fix" that back to 4px.
- **The focus ring belongs to the chip**, 1px WebCube Primary 3px out at an 8px radius
  (node 10330:16613) — not to whatever inside it has focus. `DsChip` draws it both when the
  chip itself is focused and, via `:has(:focus-visible)`, when a control inside it is. A
  ring around the 16px × alone renders as a circle floating over the next chip.

The icons are slots, not assets: the DS marks those two positions swappable, so each caller
passes its own (`IconPlus`, `IconClose`).

### `PermissionsPanel`
```
Props:
  selectedRecipients: Array // [{ id, name }] — drives the heading, the selection
                            //   strip and the empty state
  permissions:        Array // combined rows; each cell is a state string, not a boolean:
                            //   { id, name, allow, deny, delegate } where
                            //   allow/deny/delegate ∈ 'all' | 'some' | 'none'
  swapped:            Bool  // true when the panel has replaced the recipient list
                            //   instead of sitting beside it — brings in the strip

Events:
  toggle(permId, column)    // a checkbox was toggled; column ∈ 'allow' | 'deny' | 'delegate'
  deselect(recipientId)     // a selection chip's × was clicked
  show-recipients()         // the strip's "+N more" was clicked
```
It also sets `inheritAttrs: false` and binds `$attrs` onto the panel element by hand. That
is not stylistic: the template has a `Teleport` beside the panel for its tooltips, which
makes the component a fragment, and Vue turns attribute fallthrough off for fragments. The
Rights dialogs pass `id`, `role="tabpanel"` and `aria-labelledby` for the tabs pattern, and
without the explicit bind those three were being dropped — leaving the Permissions tab's
`aria-controls` pointing at an element that did not exist. **Keep the bind if you move the
`Teleport` or add a second root node.**

The panel is **presentational** — it does not mutate data. It renders each cell in one of three
states (blue = `'all'`, grey = `'some'`, empty = `'none'`), emits `toggle`, and the parent
(`RightsDialog`) applies the change to every selected recipient.

**Select all — in the column headers.** The Allow, Deny and Delegate headers each open a
small menu: Select all, Clear all, Sort: selected first, Sort: not selected first. Select all /
Clear all apply to that column for every permission and every selected recipient, and are
announced in the dialog's status region ("Allow selected for all 16 permissions"). Name keeps
its one-click sort. Built on `ActionMenu.vue` — the APG menu-button pattern from `ShareItem`'s
permission menu: focus moves in, arrows/Home/End, Escape and Tab return focus to the header,
Escape doesn't close the dialog. `ActionMenu` renders a fragment, so the panel's scoped styles
reach its trigger through `:deep()`.

Tried and dropped: a pinned "Select all" checkbox row under the headers; a "Select all ▾" menu
on the heading's line; presets (Read/display, Write/modify, Full access) on the heading's line.

**Heading and selection strip.** With one recipient selected the heading reads
`Permissions for "Joanna Lee"` — exactly as designed, and no strip, because the heading
already says who. With two or more it becomes `Permissions for 3 recipients` and a row of
removable chips appears underneath naming each one. Each is a `DsChip`, so the fill, the
stroke, the 6px radius, the 24px height and the focus ring all come from the design system;
only the 180px cap on a chip's width and the remove button in its right slot are local.

The strip clips with `overflow: clip` and a 4px `overflow-clip-margin` rather than
`overflow: hidden`. It is exactly one chip tall, and the DS focus ring sits 3px *outside*
the chip — `hidden` sliced the top and bottom off it.

The strip only exists in the **swapped (narrow) layout**. Beside the recipient list it
would just repeat the ticked rows, and charge the table a row of height to do it.

It is **always exactly one line, 24px**, whatever the selection. `measureChips()` sums
the real chip widths against the strip's width — names run from "Ana Sá" to "Dr. Wolfgang
Schmidt-Hausmann", so a fixed count would either waste the line or overrun it — and
whatever doesn't fit becomes `+N more`, a button that switches to the Recipients view.
There is no sideways scroll: a scroll here would hide names behind a gesture nobody goes
looking for, and the recipient list is already the surface built for a long selection.

The measurement puts the strip back to showing every chip before it reads the widths.
That never reaches the screen — Vue flushes both renders in the same microtask
checkpoint, before paint, and `overflow: hidden` clips the extra chips either way.
A `ResizeObserver` on the panel re-runs it when the dialog's width changes.

---

## 3. Data & behaviour details


### Mock data
- `src/data/mockSearchData.js` — the searchable people/groups/units/roles + `searchMockData(query)`.
  Row shape: `{ id, name, avatarType, avatarSrc, subText, tag }`.
- `src/data/mockPermissions.js` — the 16 permission rows, the presets per level (`TEMPLATES`),
  and `getPermissionTemplate(level)` which returns rows as `{ id, name, allow, deny, delegate }`.

### Combine semantics
When multiple recipients are selected in Rights, `RightsDialog` computes `combinedPermissions`.
For each cell it counts how many selected recipients have that permission and resolves to a
**three-way state** so the combination is visible in the table:

| State | Meaning | Checkbox |
| --- | --- | --- |
| `'all'`  | every selected recipient has it | blue (`#052474`), white check |
| `'some'` | only some recipients have it    | grey (`#D9D9D9`), white check |
| `'none'` | no selected recipient has it    | empty (white, `#ddd` border) |

**Toggling** a cell applies to **all** selected recipients at once:
- `'all'` → turn the permission **off** for everyone
- `'some'` or `'none'` → turn it **on** for everyone

With a single recipient selected a cell is only ever `'all'` or `'none'` (never grey).

### Permission presets
Switching a recipient to `Read/display` / `Write/modify` / `Full access` overwrites their table
from `TEMPLATES`. `Custom` leaves the table as-is for free editing. The template values are
illustrative placeholders — the real levels/defaults must come from the backend.

---

## 4. Integration checklist

What must be replaced/wired when building this for real:

- [ ] **Search** — replace `searchMockData()` with the real people/groups/units/roles search API (debounced).
- [ ] **Permission model** — replace `mockPermissions.js` rows, level presets, and the Allow/Deny/Delegate
      shape with the real rights model. The [combine semantics](#combine-semantics) (all/some/none)
      must be recomputed server-side or from the real per-recipient grants.
- [ ] **`done` event** — persist the recipients + their permissions (the prototype only holds state in memory).
- [ ] **`add` / `remove` / `update:permission`** — wire to create/update/delete access grants (optimistic vs. server-confirmed?).
- [ ] **`itemName`** — pass the real object name; the title reads `Rights for <itemName>` / `Share <itemName>`.
- [ ] **Avatars** — `AvatarItem type="Avatar"` expects a photo URL; the fallback icons cover User/Group/Unit/Role.
- [ ] **i18n** — all copy is hard-coded English.
- [ ] **Live-region copy** — the `role="status"` announcements ("3 results available", "X added") are
      hard-coded English strings built in the dialogs; they need to go through i18n with the rest of the copy.
- [ ] **Keep the accessibility work** — see [Accessibility](#5-accessibility). It is behaviour, not decoration,
      and it is easy to lose in a rewrite.

---

## 5. Accessibility

The **Share and Rights** dialogs were audited against **WCAG 2.2 Level AA** and the findings
fixed — 23 of 23.
Full report: [`Accessibility.md`](Accessibility.md); the interactive checklist is the
**Accessibility** tab in the prototype.

This is the part most likely to be lost when the dialogs are rebuilt, so it is worth
reading before you start rather than retrofitting afterwards.

### What is implemented, and where

| Area | Where | What it does |
| --- | --- | --- |
| **Modal semantics** | `ShareDialog.vue`, `RightsDialog.vue` | `role="dialog"` + `aria-modal`, `aria-labelledby`/`aria-describedby`, a focus trap, `Esc` to close, focus moved in on open and returned to the trigger on close. |
| **Combobox** | both dialogs | ARIA APG *editable combobox with listbox popup*. Focus stays in the input; ↑/↓ move the active option via `aria-activedescendant`; Enter selects; options are `tabindex="-1"` so Tab skips the whole list. |
| **Status announcements** | both dialogs | A permanently-rendered `role="status"` region carries result counts and add/remove confirmations. It must stay in the DOM — rendering it conditionally silences it. |
| **Obscured focus** | both dialogs | Suggestion chips go `inert` while the dropdown covers them (SC 2.4.11). |
| **Tooltips** | `composables/useTooltip.js` | SC 1.4.13: shown on focus as well as hover, dismissible with `Esc`, and hoverable via a 150 ms grace period. All four tooltips share it. |
| **Permissions table** | `PermissionsPanel.vue` | Full `role="table"/"row"/"columnheader"/"cell"` semantics, `aria-sort` on the sortable headers, and `role="checkbox"` with `aria-checked="true" \| "false" \| "mixed"` — `mixed` is exactly the partial state. |
| **Contrast tokens** | `styles/tokens.css` | `--color-neutral-200: #939393` (borders, 3.07:1) and `--color-neutral-400: #666666` (muted text, 5.74:1). Do not lighten these back. |
| **Focus ring** | `styles/reset.css` | Global `:focus-visible` — 2px `#1a3572` at 11.69:1, with `:focus:not(:focus-visible)` suppressing mouse rings. |
| **`.sr-only`** | `styles/reset.css` | Uses `clip-path: inset(50%)`. Never swap it for `display: none`, which silences live regions. |

### Things that will bite you

- **Teleported content escapes the focus trap.** `ShareItem` teleports its permission dropdown to
  `<body>`, so the dialogs bind their `keydown` handler to `document`, not to the dialog element.
  Binding it to the dialog looks correct and silently leaks focus to the page behind.
- **Teleported content also escapes scoped CSS.** `.share-tooltip` lives in the global
  `styles/tooltip.css` for exactly this reason.
- **A `role="option"` must not contain its own tab stops.** That is what `ShareItem`'s
  `subTextFocusable` prop is for — truncated text is focusable in the recipient list, but not
  inside the dropdown.
- **A scrollable container is a tab stop in Chrome even without a `tabindex`.** The results
  listbox carries an explicit `tabindex="-1"` to keep it out of the tab order.
- **Already-added rows use `aria-disabled`, not `disabled`,** so they stay focusable and are
  announced — but their click handler returns early.

### Not verified

No real screen-reader testing (NVDA / JAWS / VoiceOver), and **SC 1.4.12 Text Spacing** is
untested — the fixed heights (`.share-item` 54px, inputs 40px) are a plausible clipping risk
under user spacing overrides. Both are listed in the report's Caveats.

---

## 6. Responsive behaviour

The dialogs were designed at fixed sizes (488 / 1048 × 602). They now shrink and
reflow instead of spilling off the screen. Nothing about the wide layout changed.

### Breakpoints

| Width | Rights | Share |
| --- | --- | --- |
| ≥ 1112px | Permissions panel **beside** the list (440 + 608) | 488px |
| < 1112px | Panel **replaces** the list — two tabbed views | 488px |
| ≤ 540px | Full-bleed sheet, footer stacks | Full-bleed sheet, buttons full width |

**1112px is a content measurement, not a device size** — 440 (list) + 608 (panel) +
64 (the stage's padding). If the dialog is dropped into a host with different
chrome, re-derive it; it is not one of the `--bp-*` values in `tokens.css`.

### The narrow layout: two tabbed views

Below 1112px, advanced mode is **two views, one at a time**, not one tall scrolling
column. Stacking them was tried first and thrown away: with 50 recipients the
permissions table sat a very long scroll below the list, and once you got there you
could no longer see who you had selected.

The switch is a **tab bar**, sitting between the dialog header and the swapping area:

```
 ┌─────────────────────────────────────┐
 │ Rights for …                      ✕ │
 │ Select users and grant rights for … │
 │ ┌─────────────┬─────────────┐       │
 │ │ Recipients  │ Permissions │ ◀── always both, always visible
 │ └─────────────┴━━━━━━━━━━━━━┘       │
 │ Permissions for 3 recipients        │
 │ [Joanna Lee ×][João Morgado ×][+1 …]│
 │ Name      Allow   Deny   Delegate   │
 │ …                                   │
 │ Hide permissions view  Cancel Share │
 └─────────────────────────────────────┘
```

This replaced a pair of one-way controls — `Permissions (n) ›` in the recipient list's
section header (then labelled "Shared with:", now "Rights granted:") and `‹ Recipients`
in the panel header. They worked, but neither told you the
other view existed until you were already in it: a link pointing off to one side reads
as a label, where a tab you are not standing on reads as a place. Naming both views at
once, permanently, is the whole point.

- Both tabs keep you **inside** advanced mode — the checkboxes and the selection survive
  the trip. Only the footer link leaves advanced mode, and it clears the selection.
- The tabs carry **no counts**. Both numbers are already stated in full one line below
  the bar — the recipient list's section header counts the rows, the panel heading
  counts the selection — so a pill on the tab only answered a question the view it
  names answers anyway.
- Entering advanced mode always sets the view to `permissions`, whatever the width. So
  narrowing a wide dialog mid-edit leaves you looking at the table you were working in,
  rather than throwing you back to the list.

State lives in `RightsDialog`: `narrow` (a `matchMedia` listener on the same query the
stylesheet uses — **keep the two in step**), `narrowView`, `tabsVisible`, and the derived
`swapped` / `showPanel` / `showList`. Visibility is driven from that state rather than
from a CSS `display: none`, because the two views also need different focus behaviour.

### Scrolling

There is never more than one scroll area on screen:

| View | What scrolls |
| --- | --- |
| Side by side | the recipient list, and the table body, in their own columns |
| Recipients (narrow) | the recipient list |
| Permissions (narrow) | the table body |

The selection strip does **not** scroll — it is clipped to one line and overflows into
a `+N more` button instead, so it never competes with the table body.

### How the height is capped

`.share-dialog` carries `max-height: 100%`, which only resolves if its parent has a
**definite** height. In the prototype, `App.vue` adds `.prototype-shell--stage` on
the three dialog views, which pins the shell to `100dvh`. The gallery views keep
ordinary page scrolling.

**If you port this, the host must give the dialog's container a definite height**
(a `100dvh` overlay, or an explicit height) or `max-height: 100%` is ignored and
the dialog goes back to spilling.

### Accessibility notes on the responsive work

- The switch is a real **WAI-ARIA tab set**: `role="tablist"` / `role="tab"` with
  `aria-selected` and `aria-controls`, and each view carries `role="tabpanel"` +
  `aria-labelledby` **only while the tabs exist** (side by side there is nothing to
  label them). `aria-selected` is what announces the change, so no `role="status"`
  message is fired on a switch — that would say it twice.
- **Roving tabindex**: only the selected tab is a tab stop (`tabindex="0"`, the other
  `-1`), and ←/→/Home/End move between them with automatic activation. Verified the
  tab bar contributes exactly one stop to the dialog's tab order. The focus trap's
  `el.tabIndex >= 0` filter is what makes this work — don't remove it.
- Focus **stays on the tab** after a switch, as in any tab set. Callers that aren't a
  tab — the strip's `+N more` — pass `focusTab: true`, because they move the view and
  so must move focus with it or leave it pointing at something that has just gone
  (SC 2.4.3).
- Turning advanced mode on in the narrow layout makes the tab bar appear out of
  nowhere, so that one *does* announce through `role="status"`, and focus goes to the
  Permissions tab — the switch is then the next thing reached rather than something to
  go hunting for behind the table.
- Removing a selection chip destroys the button that was clicked, so focus is moved
  to the chip that takes its place — or to the heading when the strip disappears
  (SC 2.4.3). It waits a frame rather than a tick, because the strip re-measures first.
- The hidden view is hidden with `v-show` (`display: none`), so its controls drop out
  of the focus trap automatically — verified, the search field is not a tab stop while
  the table is showing.
- The tabs are 44px tall for SC 2.5.8 though they read as a 37px strip, and the
  selected one is marked by weight and colour as well as the underline, so it survives
  greyscale and colour deficiency.
- The footer stacks with `flex-direction: column`, **not** `column-reverse` — DOM
  order stays the visual order, so focus order still matches what is on screen.

---

## 7. Design system

- **Tokens:** `src/styles/tokens.css` (colours, spacing, radii, typography, shadows). Prefer these over
  raw hex — a few one-off hex values remain in components where a token didn't exist (e.g. `#e5e5e5`
  hover, `#d3200e` delete red, `#d9d9d9` partial checkbox) and should map to real tokens on integration.
- **Brand:** WebCube primary `#052474`.
- **Font:** self-hosted **Figtree** variable font (`src/styles/`), weights 400/500/600/700.

## 8. Figma source

File: `WebCube NEW Dialogs & Controls` (`MVZoWd5ixOh3dF5QUUEOgU`). Key frames:

| Frame | Node ID |
| --- | --- |
| Rights dialog — advanced mode + permissions table | `29577-2999` |
| Footer with "Permissions view" link | `29585-3651` |
| Link-button states (default / hover / disabled) | `29585-3633` |
| Permissions table — empty state | `29585-3750` |
| Recipient row — delete on hover | `29620-4850` |
| Search result — "Already added" | `29621-4925` |
| Partial (grey) checkbox — combined state | `29625-5575` |

---

## 9. Known limitations / decisions

- **In-memory only** — nothing persists; reload resets the dialog.
- **Combine = three-state (all/some/none) + bulk-write** (see [Combine semantics](#combine-semantics)).
- **`Custom` in Share** — the shared `ShareItem` dropdown still lists `Custom`, but the Share dialog
  hides the dropdown entirely, so it's not reachable there.
- **`RadioButton.vue`** is no longer used by either dialog (selection moved to checkboxes) but is kept
  in the component set / Components tab.
- **Partial checkbox contrast is an accepted deviation.** The grey `#d9d9d9` partial fill measures
  **1.41:1** against the white cell (SC 1.4.11 asks for 3:1), and its white tick the same, so a
  "some" checkbox can read as an empty one. This was reviewed and deliberately left as-is; the ARIA
  side is correct either way (`aria-checked="mixed"`), so screen-reader users are unaffected. Revisit
  it if the dialogs are ever taken through a formal AA conformance claim.
- **Single-page** — tab switching is local state in `App.vue`; there's no routing.

## Run locally
```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build → dist/
npm run preview  # preview the production build
```

## Share (internal & external) — external recipients

Only when `audience="internal-external"`. A search that is a complete email address (`name@domain.tld`) and matches nobody inside the organisation is offered as a new recipient at the top of the dropdown: user icon, the email as name, an orange **External** badge (`ShareItem` `tag-variant="external"`, `#fde6cc` / `#8a3f00`) and "Outside your organisation". A partial address ("maria@acme") falls through to `No results for "…"`. The internal version never offers this. Validation is a simple pattern check; real address validation and domain rules are for development.
