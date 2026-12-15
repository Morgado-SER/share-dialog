# Developer Handover — Share & Rights Dialogs

This prototype is a **design reference**, not a production integration. It demonstrates
the intended UI, states, and interactions for two access-management dialogs so they can
be rebuilt / wired up in the real WebCube application.

- **Live prototype:** https://morgado-ser.github.io/share-dialog/ (auto-deploys on push to `main`)
- **Repo:** https://github.com/Morgado-SER/share-dialog
- **Stack:** Vue 3 (`<script setup>` SFCs), Vite, plain CSS with design tokens. No state manager, no router, no runtime deps beyond Vue.

> ⚠️ All search results and permissions are **mock data**. See [Integration checklist](#4-integration-checklist) for what needs a real backend.

> ⚠️ **The prototype's Invite tab is out of scope.** It is an exploratory third variant
> (inviting external people by email), revived in December 2026 so design can keep working
> on it. Build **Share** and **Rights** only — this document covers those two.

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
or stacks vertically when there isn't room for that, see [Responsive behaviour](#6-responsive-behaviour).

- Each recipient has a **permission dropdown**: `Read/display`, `Write/modify`, `Full access`, `Custom`.
  Picking a preset fills that recipient's permission table from a template (`Custom` opens the table to edit freely).
- **Show advanced options** (footer link) expands the dialog to reveal the **permissions table**
  (columns: Name / Allow / Deny / Delegate), with sortable columns and truncation tooltips.
  The link toggles to **Hide advanced options** to collapse.
- The link is **disabled until at least one recipient exists**; hovering it while disabled shows a tooltip
  ("Please add recipients to get access to advanced options").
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
| `PermissionsPanel.vue` | The permissions table (used by Rights) |
| `ShareItem.vue` | One recipient / search-result row (shared by both dialogs) |
| `AvatarItem.vue` | Avatar for person / group / unit / role |
| `RadioButton.vue` | Radio control (currently unused in the dialogs; kept for the component set) |
| `icons/*` | Inline SVG icon components |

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
  selectedNames: String[]   // names of selected recipients (drives the title + empty state)
  permissions:   Array      // combined rows; each cell is a state string, not a boolean:
                            //   { id, name, allow, deny, delegate } where
                            //   allow/deny/delegate ∈ 'all' | 'some' | 'none'

Events:
  toggle(permId, column)    // a checkbox was toggled; column ∈ 'allow' | 'deny' | 'delegate'
```
The panel is **presentational** — it does not mutate data. It renders each cell in one of three
states (blue = `'all'`, grey = `'some'`, empty = `'none'`), emits `toggle`, and the parent
(`RightsDialog`) applies the change to every selected recipient.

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
fixed — 23 of 23. The Invite tab was not audited: its shell carries the same focus and
announcement behaviour, but its two bespoke controls (the inline permissions control and the
email-invite field) are not yet keyboard-operable.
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

| Width | Rights | Share / Invite |
| --- | --- | --- |
| ≥ 1112px | Permissions panel **beside** the list (440 + 608) | 488px |
| < 1112px | Panel **stacks under** the list; expanding adds height, not width | 488px |
| ≤ 540px | Full-bleed sheet, footer stacks | Full-bleed sheet, buttons full width |

**1112px is a content measurement, not a device size** — 440 (list) + 608 (panel) +
64 (the stage's padding). If the dialog is dropped into a host with different
chrome, re-derive it; it is not one of the `--bp-*` values in `tokens.css`.

### How the height is capped

`.share-dialog` carries `max-height: 100%`, which only resolves if its parent has a
**definite** height. In the prototype, `App.vue` adds `.prototype-shell--stage` on
the three dialog views, which pins the shell to `100dvh`. The gallery views keep
ordinary page scrolling.

**If you port this, the host must give the dialog's container a definite height**
(a `100dvh` overlay, or an explicit height) or `max-height: 100%` is ignored and
the dialog goes back to spilling.

### One scroll, not three

Stacked and expanded, `.share-dialog__main` is the **only** scroll container.
`.share-dialog__results` and `.perm-table__body` both give up their own
`overflow-y` and run at natural height, so the permissions panel simply sits
below the fold. Three nested scrollbars in a 488px column was unusable.

Those overrides are scoped to `.share-dialog--expanded`, so the un-expanded
narrow dialog keeps its single inner scroll on the recipient list (the footer
has to stay visible there).

Below 540px the permission table's action columns narrow to 72px and the header
labels drop to 12px, so "Delegate" and its sort control still fit.

### Accessibility notes on the responsive work

- The footer stacks with `flex-direction: column`, **not** `column-reverse` — DOM
  order stays the visual order, so focus order still matches what is on screen.
- The "advanced options" link gets a 44px-tall target once it is on its own row.
- `.share-dialog__main` becoming a scroll container does **not** add a tab stop
  (verified in Chrome — it has focusable children, so Chrome doesn't make it
  focusable). Tab order in the stacked layout is unchanged.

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
| Footer with "Advanced options" link | `29585-3651` |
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
