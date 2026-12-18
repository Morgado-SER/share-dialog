# Developer Handover — Share & Rights Dialogs

This prototype is a **design reference**, not a production integration. It demonstrates
the intended UI, states, and interactions for two access-management dialogs so they can
be rebuilt / wired up in the real WebCube application.

- **Live prototype:** https://morgado-ser.github.io/share-dialog/ (auto-deploys on push to `main`)
- **Repo:** https://github.com/Morgado-SER/share-dialog
- **Stack:** Vue 3 (`<script setup>` SFCs), Vite, plain CSS with design tokens. No state manager, no router, no runtime deps beyond Vue.

> ⚠️ All search results and permissions are **mock data**. See [Integration checklist](#4-integration-checklist) for what needs a real backend.

> ⚠️ **The prototype's "Rights (DS tabs)" tab is a variant, not a third dialog.** It is the
> same Rights dialog with the design system's Tabs component in place of the view switch
> drawn here — see [Rights, DS-tabs variant](#rights-ds-tabs-variant-rightsdialogdsvue).
> Build **Share** and **Rights**; the variant only decides what the view switch is made of.

---

## 1. The two dialogs

Both share the same search-and-invite core; they differ in what you can do after adding people.

### Share (`ShareDialog.vue`) — simple
Invite people to an item. Width **488px** (fluid below that — see [Responsive behaviour](#6-responsive-behaviour)).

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
| `RightsDialogDS.vue` | Variant of the above, using the DS Tabs component for the view switch |
| `DsTabs.vue` | Design system `Tabs` (WebCube, md) — both `Background` types |
| `PermissionsPanel.vue` | The permissions table (used by Rights) |
| `ShareItem.vue` | One recipient / search-result row (shared by both dialogs) |
| `AvatarItem.vue` | Avatar for person / group / unit / role |
| `RadioButton.vue` | Radio control (currently unused in the dialogs; kept for the component set) |
| `icons/*` | Inline SVG icon components |


### Rights, DS-tabs variant (`RightsDialogDS.vue`)
The same dialog, with the narrow-layout view switch supplied by the **design system's Tabs
component** (`DsTabs.vue`, ported from DS 12.4 `Tabs`, WebCube variant, size `md`) instead of
the bar drawn for this prototype. Nothing else differs — same state model, same breakpoints,
same panel, same accessibility behaviour.

It exists so the choice can be made on what the bar is *made of* rather than on what it looks
like in a screenshot, and so developers can see the dialog built out of a component they
already ship. A `tabBackground` prop picks between the DS's two `Background` types; the
prototype stage has a switch for it. See
[the DS-tabs variant](#the-ds-tabs-variant-rightsdialogdsvue) for the measurements and the
trade-offs.

### `ShareDialog` / `RightsDialog`
```
Props:
  itemName: String   // name shown in the title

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

**Heading and selection strip.** With one recipient selected the heading reads
`Permissions for "Joanna Lee"` — exactly as designed, and no strip, because the heading
already says who. With two or more it becomes `Permissions for 3 recipients` and a row of
removable chips appears underneath naming each one.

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


### `DsTabs`
```
Props:
  tabs:        Array  // [{ key, label }] — order is the tab order
  modelValue:  String // key of the selected tab (use v-model)
  background:  Bool   // DS `Background` type: false = bare, true = card
  ariaLabel:   String // names the set, e.g. "Rights views"
  idPrefix:    String // tab ids become `${idPrefix}-tab-${key}`, and
                      //   aria-controls points at `${idPrefix}-view-${key}`

Events:
  update:modelValue(key)

Exposed:
  focusTab(key)       // select a tab and move focus onto it, for callers that
                      //   aren't a tab themselves (see "+N more")
```
A port of DS 12.4 `Tabs`, WebCube variant, size `md`. The DS specifies the look; the
keyboard behaviour is the WAI-ARIA tabs pattern, which the DS does not cover. The panels
it controls must carry the matching ids — that is what `idPrefix` is for.

The DS's optional count chip on the active tab is deliberately not ported: Rights states
both counts in full a line below the bar.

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
fixed — 23 of 23. The DS-tabs variant inherits all of it: the only part that differs is the
view switch, and `DsTabs.vue` implements the same WAI-ARIA tabs pattern (one tab stop,
arrows to move, `aria-selected` carrying the state) as the bar it replaces.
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

### The DS-tabs variant (`RightsDialogDS.vue`)

Same two views, same switch *concept* — but the bar is the design system's own component
rather than one drawn here. `DsTabs.vue` is a port of DS 12.4 `Tabs`, **WebCube** variant,
size `md`, and it carries both of the DS's `Background` types:

```
 Background = False                  Background = True
 ┌─────────────────────────────┐     ┌─────────────────────────────┐
 │ Rights for …              ✕ │     │ Rights for …              ✕ │
 │ Select users and grant …    │     │ Select users and grant …    │
 │ Recipients   Permissions    │     │ ┌───────────┬────────────┐  │
 │                             │     │ │Recipients │Permissions │  │
 │ Permissions for 3 …         │     │ └───────────┴────────────┘  │
 └─────────────────────────────┘     │ Permissions for 3 …         │
   bare labels, 20px apart           └─────────────────────────────┘
                                       labels in a white card
```

Measured in the browser against the Figma variants — both match exactly:

| | Background off | Background on |
| --- | --- | --- |
| Row | `gap: 20px`, transparent | white, `border-radius: 8px`, three-layer shadow |
| Tab | 40px tall, `padding: 11px 0` | 40px tall, `padding: 10px 16px 11px` |
| Label | 16px, `line-height: normal` | same |
| Default | Regular 400, `#555555` | Regular 400 on white |
| Hover | Regular 400, `#052474` | Medium 500 `#052474` on `#f2f4f8` |
| Selected | Medium 500, `#052474` | the same, on `#e6e9f1` |
| Focus | 2px `#052474` frame, 8px radius, 7px bleed either side | 2px frame, 10px radius, 2px outside the tab |

`#f2f4f8` and `#e6e9f1` are the DS's `WebCube/5` and `WebCube/10` — the brand at 5% and 10%
over white — added to `tokens.css` as `--color-brand-tint-5` / `--color-brand-tint-10`.

**What the DS does not specify** is keyboard behaviour, so `DsTabs.vue` supplies the WAI-ARIA
tabs pattern: one tab stop for the whole set, ←/→/Home/End to move, automatic activation,
`aria-selected` carrying the change. That is the same behaviour the hand-drawn bar has, so
nothing is lost by switching.

**Things to weigh before picking one:**

- **Neither DS type has an underline.** The selected tab is Regular→Medium and `#555555`→
  `#052474`. The bar drawn for this prototype adds a 2px underline, which is a third,
  non-colour signal. Weight alone still survives a greyscale print, so both pass — the DS
  types just lean harder on colour.
- **The DS tabs are content-width and left-aligned**, where this prototype's bar is two equal
  halves of the dialog. Equal halves read more like a switch; left-aligned labels read more
  like a heading row. With exactly two views that difference is noticeable.
- **40px vs 44px.** The DS tab is 40px tall. That clears WCAG 2.2 SC 2.5.8 (24px minimum)
  comfortably; it is only the AAA target of SC 2.5.5 (44px) that it misses, which the bar
  here happened to meet. Not a blocker, worth knowing.
- **The card type's shadow is built for a card on a page**, not for a bar inside a white
  dialog — `0 100px 84px` at 5%. Inside the dialog it reads as a faint lift, and the
  separation is really coming from the `#e6e9f1` fill on the selected tab.
- **The focus frame bleeds outside the tab** in both types (7px either side when bare). At
  the dialog's gutter that puts the frame's left edge 7px nearer the dialog edge than the
  title above it. The DS draws it that way on purpose; it is simply visible here.

`PermissionsPanel`, the selection strip, `+N more`, the focus trap, the 1112px and 540px
breakpoints and the whole state model are shared with `RightsDialog.vue` unchanged.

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
