<template>
  <!-- `v-bind="$attrs"` by hand: the Teleport below makes this a fragment, so
       Vue switches attribute fallthrough off. Without this the `id`, `role`
       and `aria-labelledby` the Rights dialogs pass for the tabs pattern are
       dropped, leaving the Permissions tab's `aria-controls` pointing at
       nothing and the panel not exposed as a tabpanel. -->
  <div ref="panelRef" v-bind="$attrs" class="permissions-panel">
    <div class="permissions-panel__header">
      <div class="permissions-panel__titlebar">
        <h3 :id="titleId" ref="titleRef" class="permissions-panel__title" tabindex="-1">
          <template v-if="count === 1">Permissions for <strong>"{{ selectedRecipients[0].name }}"</strong></template>
          <template v-else-if="count > 1">Permissions for <strong>{{ count }} recipients</strong></template>
          <template v-else>Permissions</template>
        </h3>

        <!-- Test A — one menu that fills a whole column. Test C — presets
             named exactly as in the compact view's permission dropdown.
             Both sit on the heading's line, so neither costs table height. -->
        <ActionMenu
          v-if="bulk === 'menu' && permissions.length"
          class="perm-bulk"
          label="Select all permissions"
          :items="bulkMenuItems"
          @select="onBulkMenu"
        >
          Select all <IconChevronDown class="perm-bulk__chevron" />
        </ActionMenu>
        <ActionMenu
          v-else-if="bulk === 'preset' && permissions.length"
          class="perm-bulk"
          label="Apply a preset"
          :items="presetMenuItems"
          @select="onPresetMenu"
        >
          {{ activePreset ?? 'Custom' }} <IconChevronDown class="perm-bulk__chevron" />
        </ActionMenu>
      </div>

      <!-- Selection strip. Only in the swapped (narrow) layout, where the
           recipient list is off screen and nothing else says who these rights
           apply to. Beside the list it would only repeat the ticked rows.
           Only once the heading can no longer carry the names either (2+
           selected) — with one recipient the heading already says who.

           Exactly one line, always. Whatever doesn't fit becomes a count that
           leads back to the recipient list, which is the place built to handle
           a long selection — a sideways scroll here would only hide names
           behind a gesture nobody goes looking for. -->
      <ul
        v-if="showChips"
        ref="chipsRef"
        class="perm-chips"
        :aria-label="`${count} recipients selected`"
      >
        <!-- The chip itself isn't the action — the × inside it is — so it
             stays a span and only the button enters the tab order. -->
        <DsChip
          v-for="(r, i) in visibleRecipients"
          :key="r.id"
          as="li"
          class="perm-chip"
        >
          <span class="perm-chip__name">{{ r.name }}</span>
          <template #right>
            <button
              type="button"
              class="perm-chip__remove"
              :aria-label="`Remove ${r.name} from the selection`"
              @click="deselect(r.id, i)"
            >
              <IconClose class="perm-chip__remove-icon" />
            </button>
          </template>
        </DsChip>
        <li v-if="hiddenCount > 0" class="perm-chips__more-item">
          <button
            type="button"
            class="perm-chips__more"
            :aria-label="`${hiddenCount} more selected — show the recipient list`"
            @click="emit('show-recipients')"
          >
            +{{ hiddenCount }} more
          </button>
        </li>
      </ul>
    </div>

    <div class="permissions-panel__table" role="table" :aria-labelledby="titleId">
      <!-- Header (a11y #23, #24) -->
      <div class="perm-table__row perm-table__row--header" role="row">
        <template v-for="col in columns" :key="col.key">
          <!-- Test B — the column header opens a menu: fill or clear that
               column, or sort by it. Name keeps its one-click sort. -->
          <div
            v-if="bulk === 'column' && col.key !== 'name'"
            class="perm-table__cell perm-table__cell--action perm-table__colhead"
            role="columnheader"
            :aria-sort="sortCol === col.key ? (sortDir === 'asc' ? 'ascending' : 'descending') : 'none'"
          >
            <ActionMenu
              :id="`${uid}-col-${col.key}`"
              class="perm-table__sort-btn perm-table__colmenu"
              :label="`${col.label} column`"
              :items="columnMenuItems(col)"
              align="left"
              @select="key => onColumnMenu(col.key, key)"
            >
              <span>{{ col.label }}</span>
              <IconSort v-if="sortCol === col.key" class="perm-table__sort" :direction="sortDir" />
              <IconChevronDown v-else class="perm-table__colmenu-chevron" />
            </ActionMenu>
          </div>
          <button
            v-else
            :id="`${uid}-col-${col.key}`"
            type="button"
            class="perm-table__cell perm-table__sort-btn"
            :class="col.key === 'name' ? 'perm-table__cell--name' : 'perm-table__cell--action'"
            role="columnheader"
            :aria-sort="sortCol === col.key ? (sortDir === 'asc' ? 'ascending' : 'descending') : 'none'"
            @click="toggleSort(col.key)"
          >
            <span>{{ col.label }}</span>
            <IconSort class="perm-table__sort" :direction="sortCol === col.key ? sortDir : null" />
          </button>
        </template>
      </div>

      <!-- Body -->
      <div v-if="permissions.length > 0" class="perm-table__body" role="rowgroup">
        <div
          v-for="perm in sortedPermissions"
          :key="perm.id"
          class="perm-table__row"
          :data-perm-id="perm.id"
          role="row"
        >
          <div class="perm-table__cell perm-table__cell--name" role="cell">
            <span
              class="perm-table__label"
              :tabindex="labelTabIndex(perm.id)"
              @mouseenter="onLabelHover($event, perm.name)"
              @mouseleave="tip.hide()"
              @focus="onLabelHover($event, perm.name)"
              @blur="tip.hideNow()"
            >{{ perm.name }}</span>
          </div>

          <!-- One cell per permission column. Each control is a real checkbox
               with a name and a three-way state (a11y #19, #20) -->
          <div
            v-for="col in actionColumns"
            :key="col.key"
            class="perm-table__cell perm-table__cell--action"
            role="cell"
          >
            <button
              type="button"
              class="perm-checkbox"
              :class="{
                'perm-checkbox--checked': perm[col.key] === 'all',
                'perm-checkbox--partial': perm[col.key] === 'some',
              }"
              role="checkbox"
              :aria-checked="ariaChecked(perm[col.key])"
              :aria-label="`${col.label} — ${perm.name}`"
              @click="emit('toggle', perm.id, col.key)"
            >
              <svg v-if="perm[col.key] !== 'none'" width="10" height="8" viewBox="0 0 10 8" fill="none">
                <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Empty state — no recipients selected -->
      <div v-else class="perm-table__empty">
        <div class="perm-table__empty-icon" aria-hidden="true">
          <IconUser />
        </div>
        <div class="perm-table__empty-text">
          <p class="perm-table__empty-title">No recipients selected</p>
          <p class="perm-table__empty-body">Please select a recipient to manage permissions</p>
        </div>
      </div>
    </div>
  </div>

  <Teleport to="body">
    <div
      v-if="tip.visible.value"
      class="share-tooltip"
      :style="tip.style.value"
      @mouseenter="tip.cancelHide()"
      @mouseleave="tip.hide()"
    >{{ tip.text.value }}</div>
  </Teleport>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'

/* Placed on the panel element, not wherever Vue would guess — see the
   template comment. */
defineOptions({ inheritAttrs: false })

import { useTooltip } from '../composables/useTooltip.js'
import IconSort from './icons/IconSort.vue'
import IconUser from './icons/IconUser.vue'
import IconClose from './icons/IconClose.vue'
import DsChip from './DsChip.vue'
import ActionMenu from './ActionMenu.vue'
import IconChevronDown from './icons/IconChevronDown.vue'
import { getPermissionTemplate, PERMISSION_LEVELS } from '../data/mockPermissions.js'

const props = defineProps({
  /** The recipients these rights apply to — `{ id, name }` each */
  selectedRecipients: { type: Array, default: () => [] },
  permissions:        { type: Array, required: true },
  /** True when the panel has replaced the recipient list instead of sitting
   *  beside it (the narrow layout). Brings in the selection strip. */
  swapped:            { type: Boolean, default: false },
  /** Which "select all" study to show: 'menu' (A), 'column' (B), 'preset' (C) */
  bulk:               { type: String, default: 'menu' },
})

const emit = defineEmits(['toggle', 'set-column', 'clear-all', 'apply-preset', 'deselect', 'show-recipients'])

const count = computed(() => props.selectedRecipients.length)

/* The strip earns its height only when the recipient list is off screen and
   the heading can't name everyone on its own. Side by side, the ticked rows
   in the list are already the selection. */
const showChips = computed(() => props.swapped && count.value > 1)

const panelRef = ref(null)

/* ── How many chips fit on the one line ──────────────────────────────
   Measured rather than guessed: names run from "Ana Sá" to "Dr. Wolfgang
   Schmidt-Hausmann", so any fixed count would either waste the line or
   overrun it. `Infinity` means "show everything" — the state the strip is
   put into for the measurement itself. */
const chipsRef     = ref(null)
const visibleCount = ref(Infinity)

/** Width kept back for the "+N more" control; see its `min-width` in the CSS */
const MORE_RESERVE = 76

const visibleRecipients = computed(() => props.selectedRecipients.slice(0, visibleCount.value))
const hiddenCount       = computed(() => count.value - visibleRecipients.value.length)

/**
 * Work out where the line runs out.
 *
 * Every chip has to be in the DOM to be measured, so the strip is first put
 * back to showing all of them. That never reaches the screen: Vue flushes
 * both renders in the same microtask checkpoint, before the browser paints,
 * and the overflow is clipped to one line either way.
 */
function measureChips() {
  if (!showChips.value) return
  visibleCount.value = Infinity
  nextTick(() => {
    const el = chipsRef.value
    if (!el) return

    const chips = [...el.querySelectorAll('.perm-chip')]
    if (chips.length === 0) return

    const gap  = parseFloat(getComputedStyle(el).columnGap) || 0
    const room = el.clientWidth
    const width = (c, i) => c.offsetWidth + (i ? gap : 0)

    // Everything fits — no counter, no reserve needed
    if (chips.reduce((w, c, i) => w + width(c, i), 0) <= room) {
      visibleCount.value = count.value
      return
    }

    const budget = room - MORE_RESERVE - gap
    let used = 0
    let fit  = 0
    for (const [i, c] of chips.entries()) {
      used += width(c, i)
      if (used > budget) break
      fit++
    }
    // One name on screen beats none, even in a very narrow dialog
    visibleCount.value = Math.max(1, fit)
  })
}

watch(
  () => [props.selectedRecipients.map(r => r.id).join('|'), props.swapped],
  measureChips,
)

/* Re-measure when the dialog itself is resized. Width only: the strip's own
   height is fixed, so reacting to height would just feed the observer. */
let ro = null
let lastWidth = 0
onMounted(() => {
  measureChips()
  if (!window.ResizeObserver || !panelRef.value) return
  ro = new ResizeObserver(([entry]) => {
    const w = entry.contentRect.width
    if (w === lastWidth) return
    lastWidth = w
    measureChips()
  })
  ro.observe(panelRef.value)
})
onBeforeUnmount(() => ro?.disconnect())

// Column definitions drive both the header and the body cells, so their labels
// and sort keys can't drift apart
const columns = [
  { key: 'name',     label: 'Name' },
  { key: 'allow',    label: 'Allow' },
  { key: 'deny',     label: 'Deny' },
  { key: 'delegate', label: 'Delegate' },
]
const actionColumns = columns.filter(c => c.key !== 'name')

/** The state of a whole column: every row on, every row off, or a mix */
function columnState(key) {
  const rows = props.permissions
  if (rows.every(p => p[key] === 'all'))  return 'all'
  if (rows.every(p => p[key] === 'none')) return 'none'
  return 'some'
}

/* ── Test A — "Select all" menu ──────────────────────────────────────
   One item per column, ticked when that column is already full; choosing a
   ticked one clears it again. "Clear all" empties all three. */
const bulkMenuItems = computed(() => [
  ...actionColumns.map(c => ({ key: c.key, label: `${c.label} all`, checked: columnState(c.key) === 'all' })),
  { key: 'clear', label: 'Clear all', separator: true },
])

function onBulkMenu(key) {
  if (key === 'clear') return emit('clear-all')
  emit('set-column', key, columnState(key) !== 'all')
}

/* ── Test B — column header menu ─────────────────────────────────── */
function columnMenuItems(col) {
  const state = columnState(col.key)
  const sorted = sortCol.value === col.key
  return [
    { key: 'fill',  label: `Select all`,  hint: state === 'all'  ? 'Already selected' : null },
    { key: 'clear', label: `Clear all`,   hint: state === 'none' ? 'Already clear'    : null },
    { key: 'asc',   label: 'Sort: selected first',     separator: true, checked: sorted && sortDir.value === 'asc' },
    { key: 'desc',  label: 'Sort: not selected first', checked: sorted && sortDir.value === 'desc' },
  ]
}

function onColumnMenu(col, key) {
  if (key === 'fill')  return emit('set-column', col, true)
  if (key === 'clear') return emit('set-column', col, false)
  sortCol.value = col
  sortDir.value = key
}

/* ── Test C — presets ──────────────────────────────────────────────
   The same three levels the compact view offers per recipient, so the
   words already mean something by the time the user gets here. The trigger
   names the preset the table currently matches, or "Custom". */
const PRESET_HINTS = {
  'Read/display': 'View only',
  'Write/modify': 'View and edit',
  'Full access':  'Edit, delete and delegate',
}

const activePreset = computed(() => PERMISSION_LEVELS.find(level => {
  const tpl = getPermissionTemplate(level)
  return props.permissions.every(p => {
    const t = tpl.find(x => x.id === p.id)
    return t && ['allow', 'deny', 'delegate'].every(k => p[k] === (t[k] ? 'all' : 'none'))
  })
}) ?? null)

const presetMenuItems = computed(() => [
  ...PERMISSION_LEVELS.map(level => ({ key: level, label: level, hint: PRESET_HINTS[level], checked: activePreset.value === level })),
  { key: 'clear', label: 'Clear all', separator: true },
])

function onPresetMenu(key) {
  if (key === 'clear') return emit('clear-all')
  emit('apply-preset', key)
}

/** Map the three-way state onto ARIA — 'mixed' is exactly the partial state */
const ariaChecked = state =>
  state === 'all' ? 'true' : state === 'some' ? 'mixed' : 'false'

const uid     = Math.random().toString(36).slice(2, 8)
const titleId = `perm-panel-title-${uid}`

const titleRef = ref(null)

/**
 * Drop a recipient from the selection. The chip the click landed on is about
 * to be destroyed, so focus has to be placed somewhere deliberate or it falls
 * to <body>, outside the dialog (SC 2.4.3).
 */
function deselect(id, index) {
  emit('deselect', id)
  // One frame later, not one tick: the strip re-measures itself first, so the
  // chip that ends up at this index isn't settled until after that.
  nextTick(() => requestAnimationFrame(() => {
    const chips = [...(panelRef.value?.querySelectorAll('.perm-chip__remove') ?? [])]
    // Below two selected the strip disappears entirely — land on the heading
    if (chips.length === 0) titleRef.value?.focus()
    else chips[Math.min(index, chips.length - 1)].focus()
  }))
}

// Truncated permission names reveal on hover *and* on focus (a11y #17)
const tip = useTooltip()

function onLabelHover(event, text) {
  const el = event.currentTarget
  if (el.scrollWidth <= el.clientWidth) return
  tip.show(el, text)
}

/**
 * A permission name is only worth focusing when it is actually cut off.
 * Measured against the rendered cell, and refreshed when the panel resizes.
 */
const truncatedIds  = ref([])
// dataset values are strings, permission ids are numbers — compare as strings
const labelTabIndex = id => (truncatedIds.value.includes(String(id)) ? 0 : undefined)

function refreshTruncated() {
  if (!panelRef.value) return
  truncatedIds.value = [...panelRef.value.querySelectorAll('.perm-table__row')]
    .flatMap(row => {
      const el = row.querySelector('.perm-table__label')
      return el && el.scrollWidth > el.clientWidth ? [row.dataset.permId] : []
    })
}

let resizeObserver = null

onMounted(() => {
  nextTick(refreshTruncated)
  if (typeof ResizeObserver !== 'undefined' && panelRef.value) {
    resizeObserver = new ResizeObserver(refreshTruncated)
    resizeObserver.observe(panelRef.value)
  }
})
onBeforeUnmount(() => resizeObserver?.disconnect())
watch(() => props.permissions, () => nextTick(refreshTruncated), { deep: true })

const sortCol = ref(null)   // 'name' | 'allow' | 'deny' | 'delegate' | null
const sortDir = ref('asc')  // 'asc' | 'desc'

function toggleSort(col) {
  if (sortCol.value === col) {
    sortDir.value = sortDir.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortCol.value = col
    sortDir.value = 'asc'
  }
}

// Permission columns hold a three-way state; rank them so asc = most-granted first
const STATE_RANK = { all: 0, some: 1, none: 2 }

const sortedPermissions = computed(() => {
  if (!sortCol.value) return props.permissions
  return [...props.permissions].sort((a, b) => {
    let av = a[sortCol.value]
    let bv = b[sortCol.value]
    if (sortCol.value === 'name') {
      av = av.toLowerCase()
      bv = bv.toLowerCase()
    } else {
      av = STATE_RANK[av] ?? 3
      bv = STATE_RANK[bv] ?? 3
    }
    if (av < bv) return sortDir.value === 'asc' ? -1 : 1
    if (av > bv) return sortDir.value === 'asc' ? 1 : -1
    return 0
  })
})
</script>

<style scoped>
.permissions-panel {
  width: 608px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 24px 20px 20px 16px;
  overflow: hidden;
}

.permissions-panel__header {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex-shrink: 0;
}

.permissions-panel__title {
  font-size: 14px;
  font-weight: 400;
  line-height: 1;
  color: #212121;
  flex-shrink: 0;
}

/* The heading takes focus when the panel takes over the dialog; it is not a
   control, so it gets no focus ring of its own */
.permissions-panel__title:focus {
  outline: none;
}

/* ── Selection strip ── */
.perm-chips {
  display: flex;
  align-items: center;
  gap: 6px;
  /* Exactly one chip tall, whatever the selection. Wrapping is on only so the
     overflow has somewhere to go during the measurement — `overflow: hidden`
     keeps it off the screen, and `measureChips()` then trims it to what fits.
     No scrollbar: the "+N more" control is the way to the rest. */
  flex-wrap: wrap;
  height: 24px;
  /* `clip` rather than `hidden` so the DS focus ring, which sits 3px outside
     the chip, isn't sliced off at the top and bottom of a strip that is
     exactly one chip tall. The clip margin lets those 4px through and
     nothing else; the wrapped rows below are still cut. */
  overflow: hidden;
  overflow: clip;
  overflow-clip-margin: 4px;
  list-style: none;
}

/* ── Overflow counter ── */
.perm-chips__more-item {
  display: flex;
  flex-shrink: 0;
}

.perm-chips__more {
  display: inline-flex;
  align-items: center;
  /* Kept in step with MORE_RESERVE in the script */
  min-width: 76px;
  height: 24px;
  padding: 0 8px;
  background: transparent;
  /* Deliberately *not* a DS chip: it counts recipients, it isn't one, and a
     solid chip here would read as a twelfth name. It borrows the chip's
     radius and palette so it belongs to the same strip, and keeps the dashed
     edge and empty fill as the "this is a count" signal. */
  border: 1px dashed var(--color-brand-tint-30);
  border-radius: var(--radius-md);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  line-height: 16px;
  letter-spacing: 0.24px;
  color: var(--color-brand-600);
  white-space: nowrap;
  cursor: pointer;
  transition: background var(--transition-default), border-color var(--transition-default);
}

.perm-chips__more:hover {
  background: var(--color-brand-tint-5);
  border-color: var(--color-brand-tint-40);
}

/* The DS focus ring, as on the chips beside it */
.perm-chips__more:focus-visible {
  outline: 1px solid var(--color-brand-600);
  outline-offset: 3px;
  border-radius: var(--radius-lg);
}

/* The chip's shape, fill, stroke, type and 24px height are the DS component's
   — see DsChip.vue. Only what is specific to *this* use is here: a cap on the
   width, because a long name must not push the row past one line, and the
   remove button that lives in the chip's right icon slot. */
.perm-chip {
  flex-shrink: 0;
  max-width: 180px;
}

.perm-chip__name {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.perm-chip__remove {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  flex-shrink: 0;
  background: transparent;
  border-radius: 2px;
  color: inherit;
  cursor: pointer;
  transition: background var(--transition-default);
}

/* The icon button in the DS chip's right slot (node 11285:1815): a 16px square
   with 2px corners that fills WebCube/20 (#cdd3e3) on hover. Applied to the control that actually has
   the hover — the × — rather than to the whole chip, which isn't clickable. */
.perm-chip__remove:hover {
  background: var(--color-brand-tint-20);
}

/* No ring of its own: the DS draws the focus ring around the whole chip, and
   DsChip does exactly that when something inside it takes focus. */
.perm-chip__remove:focus-visible {
  outline: none;
}

.perm-chip__remove-icon {
  width: 12px;
  height: 12px;
}

.permissions-panel__title strong {
  font-weight: 600;
}

/* ── Table shell ── */
.permissions-panel__table {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  border: 1px solid #dddddd; /* structural gridline, not a control boundary */
  border-radius: 8px;
  overflow: hidden;
}

/* ── Row ── */
.perm-table__row {
  display: flex;
  align-items: stretch;
  border-bottom: 1px solid #f0f0f0;
}

.perm-table__row:last-child {
  border-bottom: none;
}

.perm-table__row--header {
  border-bottom-color: #dddddd;
  flex-shrink: 0;
}

/* ── Body (scrollable) ── */
.perm-table__body {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: #939393 #f5f5f5;
}

.perm-table__body::-webkit-scrollbar        { width: 4px; }
.perm-table__body::-webkit-scrollbar-track  { background: #f5f5f5; border-radius: 2px; }
.perm-table__body::-webkit-scrollbar-thumb  { background: #939393; border-radius: 2px; }

/* ── Empty state ── */
.perm-table__empty {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 24px;
  text-align: center;
}

.perm-table__empty-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: #f8f8f8;
  border-radius: 999px;
  color: #939393;
}

.perm-table__empty-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.perm-table__empty-title {
  font-size: 14px;
  font-weight: 600;
  color: #212121;
}

.perm-table__empty-body {
  font-size: 14px;
  font-weight: 400;
  color: #555555;
}

/* ── Cells ── */
.perm-table__cell {
  display: flex;
  align-items: center;
  height: 40px;
  background: #ffffff;
}

.perm-table__cell--name {
  flex: 1;
  min-width: 0;
  gap: 6px;
  padding: 0 16px;
  font-size: 14px;
  color: #555555;
}

.perm-table__cell--action {
  width: 90px;
  flex-shrink: 0;
  justify-content: center;
  gap: 4px;
  font-size: 14px;
}

/* Header cells */
.perm-table__row--header .perm-table__cell {
  font-weight: 600;
  color: #555555;
}

.perm-table__sort-btn {
  background: transparent;
  text-align: left;
  cursor: pointer;
  transition: background 100ms ease;
}

.perm-table__sort-btn:hover {
  background: #f5f5f5;
}

/* ── Select-all studies ── */
.permissions-panel__titlebar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  min-height: 24px;
}

/* A and C: a quiet text trigger on the heading's line, brand-coloured like
   the footer's "Hide permissions view" link so it reads as an action. */
.permissions-panel :deep(.perm-bulk) {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  height: 28px;
  margin: -2px 0;
  padding: 0 4px 0 8px;
  border-radius: var(--radius-md);
  background: transparent;
  font-size: 14px;
  font-weight: 500;
  color: var(--color-brand-600);
  white-space: nowrap;
  cursor: pointer;
  transition: background var(--transition-default);
}
.permissions-panel :deep(.perm-bulk:hover),
.permissions-panel :deep(.perm-bulk[aria-expanded="true"]) { background: var(--color-brand-tint-5); }
.permissions-panel :deep(.perm-bulk:focus-visible) {
  outline: 2px solid var(--color-border-focus);
  outline-offset: 0;
}
.permissions-panel :deep(.perm-bulk__chevron) { width: 16px; height: 16px; }

/* ActionMenu renders a fragment (trigger + teleported menu), so these scoped
   rules reach its trigger through :deep(). */

/* B: the header cell is a plain wrapper; the menu trigger fills it, and
   carries the header's own look — weight, colour, hover — itself. */
.perm-table__colhead { padding: 0; }
.permissions-panel :deep(.perm-table__colmenu) {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  width: 100%;
  height: 100%;
  background: transparent;
  font: inherit;
  font-weight: 600;
  color: #555555;
  cursor: pointer;
  transition: background 100ms ease;
}
.permissions-panel :deep(.perm-table__colmenu:hover) { background: #f5f5f5; }
.permissions-panel :deep(.perm-table__colmenu .perm-table__sort) { color: #939393; flex-shrink: 0; }
.permissions-panel :deep(.perm-table__colmenu[aria-expanded="true"]) { background: #f5f5f5; }
.permissions-panel :deep(.perm-table__colmenu-chevron) { width: 14px; height: 14px; flex-shrink: 0; color: #939393; }

/* Data cells */
.perm-table__body .perm-table__cell {
  font-weight: 400;
}

.perm-table__label {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.perm-table__sort {
  flex-shrink: 0;
  color: #939393;
}

/* ── Checkbox ── */
.perm-checkbox {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  border: 1px solid var(--color-border);
  border-radius: 4px;
  background: #ffffff;
  flex-shrink: 0;
  transition: background 100ms ease, border-color 100ms ease;
}

.perm-checkbox--checked {
  background: #052474;
  border-color: #052474;
}

/* Partial — checked for some, but not all, selected recipients */
.perm-checkbox--partial {
  background: #d9d9d9;
  border-color: #d9d9d9;
}

/* ── Responsive ──────────────────────────────────────────────────────
   Below 1112px the panel is no longer a 608px column beside the list —
   it has replaced the list and fills the dialog. Its internal layout is
   unchanged, so the header stays put and the table body is still the
   only thing that scrolls.                                            */
@media (max-width: 1111px) {
  .permissions-panel {
    width: auto;
    flex: 1 1 auto;
    min-width: 0;
    padding: 20px 20px 16px;
  }
}

@media (max-width: 540px) {
  .permissions-panel {
    padding: 16px 16px 16px;
  }

  /* Narrow the action columns and tighten the labels so "Delegate" and
     its sort control still fit without the column clipping */
  .perm-table__cell--action {
    width: 72px;
    gap: 2px;
  }

  .perm-table__row--header .perm-table__cell--action {
    font-size: 12px;
  }

  .perm-table__cell--name {
    padding: 0 12px;
  }
}
</style>
