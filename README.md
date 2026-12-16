# Share Dialog

A Vue 3 + Vite prototype for the WebCube / Doxis design system, covering two related access-management dialogs built from the same components.

## 🔗 Live prototype

**[morgado-ser.github.io/share-dialog](https://morgado-ser.github.io/share-dialog/)**

> **Developers:** see **[HANDOVER.md](HANDOVER.md)** for component APIs, behaviour specs,
> the mock-data → backend integration checklist, and Figma source references.

The prototype has five tabs:

| Tab | What it shows |
| --- | --- |
| **Share** | The simple dialog — invite people to an item. |
| **Rights** | The advanced dialog — invite people *and* manage granular permissions. |
| **Invite** | Exploratory — inviting **external** people by email. Not part of the handoff. |
| **Components** | The building blocks (avatars, share items, suggestion chips, link-button states). |
| **Accessibility** | The WCAG 2.2 audit as an interactive checklist. |

## The two dialogs

Both dialogs share a search-and-invite core: search people, groups, units, or roles, add them, and see who the item is shared with.

### Share (simple)

The lightweight variant for quickly inviting people.

- Search results show an **Add** button; already-added people surface with an **"Already added"** label.
- The "Shared with" list shows each recipient with a **delete icon** that appears on row hover.
- No permission controls — the intent is simply to grant access.

### Rights (advanced)

The full variant for fine-grained access control.

- Each recipient has a **permission dropdown**: *Read/display*, *Write/modify*, *Full access*, or *Custom* — each preset fills the permissions table accordingly.
- **Show advanced options** expands the dialog to reveal a per-permission **table** (Allow / Deny / Delegate) with sortable columns and truncation tooltips.
- **Multi-select checkboxes** let you pick several recipients at once; the table then shows their **combined** permissions — each cell is checked (all selected have it), **grey** (only some have it), or empty (none) — and edits apply to everyone selected.
- Deselect everyone to see the table's empty state; the link toggles back to **Hide advanced options** to collapse.

## Responsive

Both dialogs reflow rather than spilling off a narrow window.

- **Wide (≥1112px)** — advanced options opens the permissions panel *beside* the recipient list, as designed.
- **Narrower** — the panel **replaces** the list instead, and the two become **tabs**: `Recipients 11 | Permissions 3`, both named on screen at all times so neither view can be missed. Arrow keys move between them. You never scroll past the recipients to reach the table, and there is never more than one scroll area on screen.
- **≤540px** — the dialog becomes a full-bleed sheet: tighter padding, stacked footer, full-width buttons, and a narrower permissions table.

In the narrow layout, with two or more recipients selected, the panel heading is
followed by a **row of removable chips** naming each one — so "which of my 50
recipients does this apply to?" has an answer wherever you are in the table. The row
is always exactly one line: whatever doesn't fit becomes `+N more`, which takes you
to the Recipients tab rather than hiding names behind a sideways scroll.

**Rights (rails)** in the nav is a variant of the same dialog that swaps the tab bar for
vertical rails on the dialog's edges — the view you are not in sits on the side it lives
on. It is a separate component (`RightsDialogEdge.vue`) so the two can be opened at the
same width and compared. A rail spends 44px of width instead of 44px of height, which at
420×820 is worth two more rows of the permissions table.

The dialog always caps itself at the height of the space it is given. See
[HANDOVER.md § 6](HANDOVER.md#6-responsive-behaviour) for the state model and the one
thing a host app has to provide.

## Tech

- **Vue 3** (`<script setup>` SFCs) + **Vite**
- Design tokens as CSS custom properties (`src/styles/tokens.css`)
- Self-hosted **Figtree** variable font
- No runtime dependencies beyond Vue

### Invite (exploratory)

Revived from the archive in December 2026 to continue exploring the flow. **Not part of the
developer handoff** — see [`HANDOVER.md`](HANDOVER.md), which covers Share and Rights only.

- Search results appear in a **dropdown**, with click-to-add rows.
- An inline **permissions control** (*Read* / *Write* / *Full access*) sits inside the search
  input, shown only while searching for an internal user.
- An **Invite** button beside the field enables once the typed address reaches its TLD
  (e.g. `johndoe@doxis.c`), for inviting someone who isn't in the directory.
- Once the search stops matching, the dropdown and permissions control disappear, leaving
  the user typing just an email address.

Its dialog shell carries the same accessibility behaviour as Share and Rights — focus trap,
Escape, focus return, status announcements. The two Invite-specific controls above are still
the original September implementation and are **not** yet keyboard-operable; they were left
as-is deliberately, so the flow can be redesigned before that work is invested.

## Project structure

```
src/
├── App.vue                      # Prototype shell + tab navigation
├── components/
│   ├── ShareDialog.vue          # Share dialog (simple)
│   ├── RightsDialog.vue         # Rights dialog (advanced)
│   ├── InviteDialog.vue         # Invite dialog (exploratory)
│   ├── PermissionsPanel.vue     # Advanced permissions table
│   ├── ShareItem.vue            # Recipient / search-result row
│   ├── AvatarItem.vue           # Avatar (person, group, unit, role)
│   ├── SuggestionChip.vue       # Suggested-recipient chip
│   ├── AccessibilityReport.vue  # The Accessibility tab
│   ├── RadioButton.vue
│   └── icons/                   # Inline SVG icon components
├── composables/
│   └── useTooltip.js            # Tooltip behaviour (hover + focus, SC 1.4.13)
├── data/
│   ├── mockSearchData.js        # Mock people/groups/units/roles
│   ├── mockPermissions.js       # Permission rows + presets
│   └── accessibilityFindings.js # Audit findings behind the Accessibility tab
└── styles/                      # Design tokens, reset, fonts, tooltip
```

> Search and permission data are **mock/placeholder** only — this is a design prototype, not a production integration.

## Run locally

```bash
npm install
npm run dev      # dev server at http://localhost:5173
npm run build    # production build to dist/
npm run preview  # preview the production build
```

## Deployment

The live prototype **deploys automatically** to GitHub Pages on every push to `main`,
via the [`Deploy to GitHub Pages`](.github/workflows/deploy.yml) workflow (build with
Vite → publish `dist/`). No manual step is needed — push to `main` and the live link
updates once the workflow finishes.

The Vite `base` is set to `/share-dialog/` for production builds so assets resolve under
the repository subpath.
