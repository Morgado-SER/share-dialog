<template>
  <div
    ref="dialogRef"
    class="share-dialog"
    :class="{ 'share-dialog--expanded': isExpanded }"
    role="dialog"
    aria-modal="true"
    :aria-labelledby="titleId"
    :aria-describedby="descId"
    tabindex="-1"
  >

    <!-- Status region — permanently in the DOM so changes are announced (a11y #6, #8) -->
    <p class="sr-only" role="status" aria-live="polite">{{ statusMessage }}</p>

    <!-- ── Header ── -->
    <div class="share-dialog__header">
      <div class="share-dialog__header-inner">
        <h2 :id="titleId" class="share-dialog__title">
          Rights for <span class="share-dialog__item-name">{{ itemName }}</span>
        </h2>
        <button
          class="share-dialog__close"
          type="button"
          aria-label="Close dialog"
          @click="emit('close')"
        >
          <IconClose />
        </button>
      </div>
      <p :id="descId" class="share-dialog__subtitle">
        Grant rights for individuals, groups, teams, or roles.
      </p>
    </div>

    <!-- ── Main (row layout: rail + view + rail) ── -->
    <div class="share-dialog__main">

      <!-- ── View rail, left ──
           Shown while the permissions table is on screen. The recipient list
           is the view it replaced, so the way back to it sits on the edge the
           list went out by. The rail is the list's edge, peeking in. -->
      <button
        v-if="railsVisible && narrowView === 'permissions'"
        ref="recipientsRailRef"
        type="button"
        class="view-rail view-rail--left"
        :aria-label="`Recipients, ${recipients.length} added. Show the recipient list.`"
        @click="openRecipientsView"
      >
        <IconChevronDown class="view-rail__icon view-rail__icon--left" />
        <span class="view-rail__label">Recipients</span>
        <span class="view-rail__count">{{ recipients.length }}</span>
      </button>

      <!-- Left: search + results -->
      <div
        v-show="showList"
        :id="`${uid}-view-recipients`"
        class="share-dialog__body"
      >

        <!-- Search field — results appear in a dropdown anchored to the input -->
        <div class="share-dialog__search">
          <label :for="inputId" class="share-dialog__label">
            Search people, groups, units, or roles
          </label>

          <div ref="searchWrapRef" class="search-anchor">
            <input
              :id="inputId"
              ref="searchInputRef"
              v-model="searchQuery"
              type="text"
              class="share-dialog__input"
              :class="{ 'share-dialog__input--active': searchQuery.length > 0 }"
              placeholder="Search by name or email"
              autocomplete="off"
              role="combobox"
              aria-autocomplete="list"
              :aria-expanded="dropdownOpen"
              :aria-controls="listboxId"
              :aria-activedescendant="activeOptionId"
              @focus="dropdownOpen = searchQuery.length > 0"
              @click="dropdownOpen = searchQuery.length > 0"
              @keydown="onComboKeydown"
            />

            <!-- Results dropdown — click a row to add; already-added people
                 are shown for context with an "Already added" label -->
            <div
              v-if="dropdownOpen"
              :id="listboxId"
              class="results-dropdown"
              role="listbox"
              aria-label="Search results"
              tabindex="-1"
            >
              <button
                v-for="(result, i) in searchResults"
                :key="result.id"
                :id="optionId(i)"
                type="button"
                tabindex="-1"
                class="results-dropdown__option"
                :class="{
                  'results-dropdown__option--disabled': result.added,
                  'results-dropdown__option--active': i === activeIndex,
                }"
                role="option"
                :aria-selected="i === activeIndex"
                :aria-disabled="result.added || null"
                @click="onOptionClick(result)"
              >
                <ShareItem
                  type="Secondary"
                  :name="result.name"
                  :sub-text="result.subText"
                  :tag="result.tag"
                  :avatar-type="result.avatarType"
                  :avatar-src="result.avatarSrc"
                  :added="result.added"
                  :permission-control="false"
                  :hide-action="!result.added"
                  :sub-text-focusable="false"
                />
              </button>

              <p v-if="searchResults.length === 0" class="results-dropdown__empty">
                No results for "{{ searchQuery }}"
              </p>
            </div>
          </div>
        </div>

        <!-- Suggested recipients — one click adds them, same as a dropdown row.
             Inert while the dropdown covers them (a11y #5) -->
        <div
          v-if="suggestions.length > 0"
          class="suggestions"
          :inert="dropdownOpen || null"
        >
          <SuggestionChip
            v-for="s in suggestions"
            :key="s.id"
            :label="s.name"
            @select="handleAdd(s)"
          />
        </div>

        <!-- Shared-with list -->
        <div
          v-if="recipients.length > 0"
          ref="resultsRef"
          class="share-dialog__results"
          :inert="dropdownOpen || null"
          @scroll="onResultsScroll"
        >
          <div class="share-dialog__section-header">
            <span class="share-dialog__section-label">Shared with:</span>
          </div>
          <ul class="share-dialog__list" role="list">
            <li v-for="recipient in recipients" :key="recipient.id">
              <ShareItem
                type="Tertiary"
                :name="recipient.name"
                :sub-text="recipient.subText"
                :tag="recipient.tag"
                :avatar-type="recipient.avatarType"
                :avatar-src="recipient.avatarSrc"
                :permission="recipient.permission"
                :advanced="advancedMode"
                :selected="advancedMode && selectedIds.includes(recipient.id)"
                @select="handleSelect(recipient.id)"
                @update:permission="updatePermission(recipient.id, $event)"
                @remove="removeRecipient(recipient.id)"
              />
            </li>
          </ul>
        </div>

        <!-- Empty state -->
        <div v-else class="share-dialog__list-area">
          <div class="share-dialog__empty">
            <div class="share-dialog__empty-icon" aria-hidden="true">
              <IconUser />
            </div>
            <div class="share-dialog__empty-text">
              <p class="share-dialog__empty-title">No recipients added yet</p>
              <p class="share-dialog__empty-body">
                Search for people, groups, units,<br />or roles to grant access.
              </p>
            </div>
          </div>
        </div>

      </div>

      <!-- Right: permissions panel -->
      <Transition name="panel">
        <PermissionsPanel
          v-if="showPanel"
          :id="`${uid}-view-permissions`"
          ref="panelRef"
          :selected-recipients="selectedRecipients"
          :permissions="combinedPermissions"
          :swapped="swapped"
          @toggle="togglePermission"
          @deselect="handleSelect"
          @show-recipients="openRecipientsView"
        />
      </Transition>

      <!-- ── View rail, right ──
           Shown while the recipient list is on screen. The table lives off to
           the right — where it sits in the wide layout — so that is the edge
           it is reached by. One rail at a time: the one you are not on. -->
      <button
        v-if="railsVisible && narrowView === 'recipients'"
        ref="permissionsRailRef"
        type="button"
        class="view-rail view-rail--right"
        :aria-label="`Permissions, for ${selectedIds.length} selected ${selectedIds.length === 1 ? 'recipient' : 'recipients'}. Show the permissions table.`"
        @click="openPermissionsView"
      >
        <IconChevronDown class="view-rail__icon view-rail__icon--right" />
        <span class="view-rail__label">Permissions</span>
        <span class="view-rail__count">{{ selectedIds.length }}</span>
      </button>

    </div>

    <!-- ── Footer ── -->
    <div class="share-dialog__footer" :class="{ 'share-dialog__footer--bordered': isScrolled }">
      <button
        type="button"
        class="share-dialog__link"
        :class="{ 'share-dialog__link--disabled': advancedDisabled }"
        :aria-disabled="advancedDisabled"
        @click="handleAdvancedOptions"
        @mouseenter="onAdvHover"
        @mouseleave="advTip.hide()"
        @focus="onAdvHover"
        @blur="advTip.hideNow()"
      >
        {{ advancedMode ? 'Hide advanced options' : 'Show advanced options' }}
      </button>

      <div class="share-dialog__footer-actions">
      <button
        type="button"
        class="share-dialog__btn share-dialog__btn--secondary"
        @click="emit('cancel')"
      >
        Cancel
      </button>
      <button
        type="button"
        class="share-dialog__btn share-dialog__btn--primary"
        @click="emit('done')"
      >
        Share
      </button>
      </div>
    </div>

    <!-- Tooltip for the disabled "Advanced options" link -->
    <Teleport to="body">
      <div
        v-if="advTip.visible.value"
        class="adv-tooltip"
        :style="advTip.style.value"
        @mouseenter="advTip.cancelHide()"
        @mouseleave="advTip.hide()"
      >
        Please add recipients to get access to advanced options
      </div>
    </Teleport>

  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'
import IconClose        from './icons/IconClose.vue'
import IconUser         from './icons/IconUser.vue'
import IconChevronDown  from './icons/IconChevronDown.vue'
import ShareItem        from './ShareItem.vue'
import SuggestionChip   from './SuggestionChip.vue'
import PermissionsPanel from './PermissionsPanel.vue'
import { useTooltip }   from '../composables/useTooltip.js'
import { searchMockData, getSuggestions } from '../data/mockSearchData.js'
import { getPermissionTemplate } from '../data/mockPermissions.js'

const props = defineProps({
  itemName: {
    type: String,
    default: '[name of task, doc, e-file]',
  },
})

const emit = defineEmits(['close', 'cancel', 'done', 'add', 'advanced-options'])

const searchQuery    = ref('')
const isScrolled     = ref(false)
const resultsRef     = ref(null)
const recipients     = ref([])
const selectedIds    = ref([])
const advancedMode   = ref(false)

// ── Modal focus behaviour (a11y #1, #2, #3) ──
const dialogRef = ref(null)

const FOCUSABLE = 'a[href], button:not([disabled]), input, select, textarea, [tabindex]:not([tabindex="-1"])'

/**
 * Focusable elements inside the dialog, skipping anything inert or hidden.
 * ShareItem teleports its permission dropdown to <body>, so it lives outside
 * the dialog element — include it explicitly or the trap would make those
 * options unreachable by keyboard.
 */
function focusableEls() {
  if (!dialogRef.value) return []
  const roots = [dialogRef.value, ...document.querySelectorAll('.perm-dropdown')]
  return roots.flatMap(root =>
    [...root.querySelectorAll(FOCUSABLE)].filter(
      el => !el.closest('[inert]') && el.offsetParent !== null && el.tabIndex >= 0
    )
  )
}

function onDialogKeydown(e) {
  // Escape closes the dropdown first, then the dialog
  if (e.key === 'Escape') {
    if (dropdownOpen.value) dropdownOpen.value = false
    else emit('close')
    return
  }

  if (e.key !== 'Tab') return
  const els = focusableEls()
  if (els.length === 0) return

  const first = els[0]
  const last  = els[els.length - 1]

  if (e.shiftKey && document.activeElement === first) {
    e.preventDefault()
    last.focus()
  } else if (!e.shiftKey && document.activeElement === last) {
    e.preventDefault()
    first.focus()
  }
}

// Listen on document, not the dialog: the permission dropdown is teleported to
// <body>, so key events raised inside it never bubble through the dialog and the
// trap would let focus escape.
onMounted(() => {
  document.addEventListener('keydown', onDialogKeydown)
  // Move focus in on open, so the dialog's name and description are announced
  nextTick(() => dialogRef.value?.focus())
})
onBeforeUnmount(() => document.removeEventListener('keydown', onDialogKeydown))

// ── Results dropdown ──
const dropdownOpen  = ref(false)
const searchWrapRef = ref(null)
const searchInputRef = ref(null)

// Typing opens the dropdown; clearing the query closes it
watch(searchQuery, q => { dropdownOpen.value = q.length > 0 })

function onDocumentClick(e) {
  if (searchWrapRef.value && !searchWrapRef.value.contains(e.target)) {
    dropdownOpen.value = false
  }
}

onMounted(()       => document.addEventListener('click', onDocumentClick))
onBeforeUnmount(() => document.removeEventListener('click', onDocumentClick))

// The dialog expands (and reveals the permissions panel) only in advanced mode
const isExpanded = computed(() => advancedMode.value)

/* ── Drill-down below the side-by-side breakpoint ──
   Under 1112px there is no room for the panel beside the list, so advanced
   mode *replaces* the list instead of stacking under it. The query is the
   same one the stylesheet uses; keep the two in step. */
const SWAP_QUERY = '(max-width: 1111px)'
const narrow     = ref(false)
const panelRef   = ref(null)

let swapMq = null
const onSwapChange = e => { narrow.value = e.matches }

onMounted(() => {
  swapMq = window.matchMedia(SWAP_QUERY)
  narrow.value = swapMq.matches
  swapMq.addEventListener('change', onSwapChange)
})
onBeforeUnmount(() => swapMq?.removeEventListener('change', onSwapChange))

/* Narrow, advanced mode is a two-view drill-down rather than one screen:
   the recipient list (where you pick who) and the permissions table (where
   you set what). Only one is on screen at a time, and `narrowView` says
   which. Above the breakpoint both are visible and this is ignored. */
const narrowView = ref('recipients')

const recipientsRailRef  = ref(null)
const permissionsRailRef = ref(null)

/** The rails exist only where the two halves can't both be on screen */
const railsVisible = computed(() => narrow.value && advancedMode.value)

/** True when the panel has taken over the dialog rather than sitting beside it */
const swapped  = computed(() => narrow.value && advancedMode.value && narrowView.value === 'permissions')
const showPanel = computed(() => advancedMode.value && (!narrow.value || narrowView.value === 'permissions'))
const showList  = computed(() => !advancedMode.value || !narrow.value || narrowView.value === 'recipients')

/* Moving between the views is a navigation, not a tab change: only one rail
   is ever on screen, so there is no `aria-selected` to carry the news. Each
   move announces through the dialog's status region and takes focus with it —
   onto the rail that leads back the other way, which is the one that has just
   appeared on the opposite edge (SC 2.4.3). */

/** "Joanna Lee" or "3 recipients" — whatever the panel heading will say */
const selectionLabel = computed(() => {
  const sel = selectedRecipients.value
  return sel.length === 1 ? sel[0].name : `${sel.length} recipients`
})

function openPermissionsView() {
  narrowView.value = 'permissions'
  statusMessage.value = `Permissions for ${selectionLabel.value}. Showing the permissions table.`
  nextTick(() => recipientsRailRef.value?.focus())
}

function openRecipientsView() {
  narrowView.value = 'recipients'
  statusMessage.value = 'Recipients. Showing the list of recipients.'
  nextTick(() => permissionsRailRef.value?.focus())
}

const selectedRecipients = computed(() =>
  recipients.value.filter(r => selectedIds.value.includes(r.id))
)

// Combined permissions across all selected recipients. Each cell resolves to a
// three-way state so the combination is visible:
//   'all'  → every selected recipient has it   (blue checkbox)
//   'some' → only some recipients have it       (grey checkbox)
//   'none' → no selected recipient has it       (empty checkbox)
// Toggling a cell (togglePermission) then applies to all selected recipients.
const combinedPermissions = computed(() => {
  const sel = selectedRecipients.value
  if (sel.length === 0) return []
  return sel[0].customPerms.map(row => {
    const merged = { id: row.id, name: row.name }
    for (const col of ['allow', 'deny', 'delegate']) {
      const on = sel.filter(r => {
        const p = r.customPerms.find(x => x.id === row.id)
        return !!(p && p[col])
      }).length
      merged[col] = on === 0 ? 'none' : on === sel.length ? 'all' : 'some'
    }
    return merged
  })
})

// Advanced options is unavailable until there is at least one recipient
const advancedDisabled = computed(() => recipients.value.length === 0)

// Explains why the "Advanced options" link is disabled. Shown on hover and on
// keyboard focus — the link is aria-disabled, so it stays focusable (a11y #16)
const advTip = useTooltip()

function onAdvHover(e) {
  if (!advancedDisabled.value) return
  advTip.show(e.currentTarget, undefined, 'left')
}

// ── Status announcements (a11y #6, #8) ──
const statusMessage = ref('')

// Suggested recipients, minus anyone already added
const suggestions = computed(() =>
  getSuggestions().filter(s => !recipients.value.some(r => r.id === s.id))
)

// Show all matches; mark the ones already added so they render with the
// permission control instead of the Add button
const searchResults = computed(() => {
  return searchMockData(searchQuery.value).map(r => {
    const existing = recipients.value.find(x => x.id === r.id)
    return {
      ...r,
      added:      !!existing,
      permission: existing ? existing.permission : 'Read/display',
    }
  })
})

// Announce how many results the current query found (a11y #6)
watch([searchResults, dropdownOpen], () => {
  if (!dropdownOpen.value) return
  const n = searchResults.value.length
  statusMessage.value = n === 0
    ? `No results for ${searchQuery.value}`
    : `${n} result${n === 1 ? '' : 's'} available`
})

// Already-added rows use aria-disabled, so they stay focusable but must not
// add again (a11y #15)
function onOptionClick(result) {
  if (result.added) return
  handleAdd(result)
}

function checkOverflow(el) {
  if (!el) return
  isScrolled.value = Math.round(el.scrollTop + el.clientHeight) < el.scrollHeight
}

function onResultsScroll(e) {
  checkOverflow(e.target)
}

watch([searchResults, recipients], () => {
  isScrolled.value = false
  nextTick(() => checkOverflow(resultsRef.value))
})

function handleAdd(result) {
  recipients.value.push({
    ...result,
    permission:  'Read/display',
    customPerms: getPermissionTemplate('Read/display'),
  })
  searchQuery.value = ''
  // Set after clearing the query, so the results watcher can't overwrite it
  nextTick(() => { statusMessage.value = `${result.name} added` })
  emit('add', result)
}

// Enter advanced mode: expand the dialog + show the permissions panel.
// Auto-select the first recipient so the panel always has content.
function handleAdvancedOptions() {
  if (advancedDisabled.value) return
  if (advancedMode.value) {
    // Already expanded → collapse back to the compact (initial) view
    advancedMode.value = false
    selectedIds.value = []
    narrowView.value = 'recipients'
  } else {
    // First expand → focus the first recipient
    advancedMode.value = true
    selectedIds.value = [recipients.value[0].id]
    // Land on the table, not the list: it is what the link promises, and it
    // is what a wide dialog shows. Narrowing a wide dialog mid-edit then
    // keeps you where you were rather than throwing you back to the list.
    narrowView.value = 'permissions'
    if (narrow.value) {
      statusMessage.value =
        `Advanced options. Showing Permissions for ${recipients.value[0].name}. A Recipients control is on the left edge.`
      // Put the caret on the rail that has just appeared, so the way back is
      // the next thing reached rather than something to go hunting for behind
      // the table.
      nextTick(() => recipientsRailRef.value?.focus())
    }
  }
  emit('advanced-options')
}

// Toggle a recipient in/out of the selection (true multi-select checkbox)
function handleSelect(id) {
  const i = selectedIds.value.indexOf(id)
  if (i === -1) selectedIds.value.push(id)
  else selectedIds.value.splice(i, 1)
}

function updatePermission(id, permission) {
  const r = recipients.value.find(r => r.id === id)
  if (!r) return
  r.permission = permission

  if (permission === 'Custom') {
    // Custom needs the table — switch to advanced mode and focus this recipient
    advancedMode.value = true
    selectedIds.value = [id]
  } else {
    r.customPerms = getPermissionTemplate(permission)
  }
}

// Toggle a permission cell for every currently-selected recipient at once.
// 'all' → turn off for everyone; 'some'/'none' → turn on for everyone.
function togglePermission(permId, column) {
  const current = combinedPermissions.value.find(p => p.id === permId)
  if (!current) return
  const newVal = current[column] !== 'all'
  for (const r of selectedRecipients.value) {
    const p = r.customPerms.find(x => x.id === permId)
    if (p) p[column] = newVal
  }
}

function removeRecipient(id) {
  const gone = recipients.value.find(r => r.id === id)
  recipients.value = recipients.value.filter(r => r.id !== id)
  selectedIds.value = selectedIds.value.filter(sid => sid !== id)
  // No recipients left → drop back to the compact (non-advanced) view
  if (recipients.value.length === 0) advancedMode.value = false
  if (gone) nextTick(() => { statusMessage.value = `${gone.name} removed` })
  // The control that triggered this (trash icon or menu item) has just been
  // destroyed along with the row, so focus would fall to <body>, outside the
  // dialog. Put it back on the search input (SC 2.4.3).
  nextTick(() => searchInputRef.value?.focus())
}

// Stable IDs for accessibility
const uid     = Math.random().toString(36).slice(2, 8)
const titleId = computed(() => `share-dialog-title-${uid}`)
const descId  = computed(() => `share-dialog-desc-${uid}`)
const inputId = computed(() => `share-dialog-search-${uid}`)

// ── Combobox keyboard pattern (a11y #4) ──
// ARIA APG "editable combobox with listbox popup": focus never leaves the
// input. ↑/↓ move an *active* option, which the input points at with
// aria-activedescendant; Enter selects it. The options are therefore taken out
// of the tab order — Tab moves past the whole combobox, as expected.
const activeIndex = ref(-1)

const listboxId      = computed(() => `${uid}-listbox`)
const optionId       = i => `${uid}-option-${i}`
const activeOptionId = computed(() =>
  dropdownOpen.value && activeIndex.value >= 0 ? optionId(activeIndex.value) : null
)

// A new query, or a closed dropdown, clears the active option
watch([searchResults, dropdownOpen], () => { activeIndex.value = -1 })

function moveActive(delta) {
  const n = searchResults.value.length
  if (n === 0) return
  activeIndex.value =
    activeIndex.value === -1
      ? (delta > 0 ? 0 : n - 1)
      : (activeIndex.value + delta + n) % n
  // Keep the active option inside the scrollable dropdown
  nextTick(() => {
    document.getElementById(optionId(activeIndex.value))
      ?.scrollIntoView({ block: 'nearest' })
  })
}

function onComboKeydown(e) {
  // Home/End are left alone — in an editable combobox they move the caret
  if (e.key === 'ArrowDown' || e.key === 'ArrowUp') {
    e.preventDefault()
    if (!dropdownOpen.value) {
      if (searchQuery.value.length === 0) return
      dropdownOpen.value = true
      nextTick(() => moveActive(e.key === 'ArrowDown' ? 1 : -1))
      return
    }
    moveActive(e.key === 'ArrowDown' ? 1 : -1)
  } else if (e.key === 'Enter' && activeIndex.value >= 0) {
    e.preventDefault()
    const result = searchResults.value[activeIndex.value]
    if (result) onOptionClick(result)
  }
  // Escape is handled by the dialog-level handler (dropdown first, then dialog)
}
</script>

<style scoped>
/* ── Shell ── */
.share-dialog {
  display: flex;
  flex-direction: column;
  width: 488px;
  height: 602px;
  /* Never outgrow the space it is given. The stage has a definite height,
     so the percentage resolves and the dialog shrinks instead of spilling. */
  max-width: 100%;
  max-height: 100%;
  background: var(--color-neutral-0);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-xl);
  overflow: hidden;
  transition: width 240ms ease, height 240ms ease;
}

.share-dialog--expanded {
  width: 1048px;
}

/* ── Header ── */
.share-dialog__header {
  flex-shrink: 0;
}

.share-dialog__header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4);
  padding: 20px 20px 4px;
}

.share-dialog__title {
  font-size: 20px;
  font-weight: var(--weight-medium);
  line-height: 1;
  color: var(--color-brand-600);
  flex: 1;
}

.share-dialog__item-name {
  font-weight: inherit;
}

.share-dialog__close {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  flex-shrink: 0;
  color: var(--color-neutral-700);
  border-radius: var(--radius-sm);
  transition: color var(--transition-default), background var(--transition-default);
}

.share-dialog__close:hover {
  color: var(--color-brand-600);
  background: var(--color-brand-50);
}

.share-dialog__subtitle {
  font-size: var(--text-sm);
  font-weight: var(--weight-normal);
  line-height: 20px;
  color: var(--color-neutral-500);
  padding: 8px 20px 0;
}

/* ── Main row wrapper ── */
.share-dialog__main {
  display: flex;
  flex-direction: row;
  flex: 1 0 0;
  min-height: 0;
  overflow: hidden;
}

/* ── Body (left column) ── */
.share-dialog__body {
  display: flex;
  flex-direction: column;
  flex: 1 0 0;
  min-width: 0;
  min-height: 0;
  padding-top: 24px;
  overflow: hidden;
}

/* When expanded, the left column is a fixed 440px beside the panel */
.share-dialog--expanded .share-dialog__body {
  flex: 0 0 440px;
  width: 440px;
}

/* ── Panel transition ── */
.panel-enter-active,
.panel-leave-active {
  transition: opacity 200ms ease, transform 200ms ease;
}
.panel-enter-from,
.panel-leave-to {
  opacity: 0;
  transform: translateX(12px);
}

/* ── Search field ── */
.share-dialog__search {
  display: flex;
  flex-direction: column;
  gap: 6px;
  /* No bottom padding — what follows (chips / results) owns its own top
     spacing, so the gap below the input matches the design exactly */
  padding: 0 20px;
  flex-shrink: 0;
}

.share-dialog__label {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  color: var(--color-neutral-700);
}

.share-dialog__input {
  width: 100%;
  height: 40px;
  padding: 3px 3px 3px 8px;
  background: var(--color-neutral-0);
  border: 1px solid var(--color-neutral-200);
  border-radius: var(--radius-lg);
  font-size: var(--text-base);
  font-weight: var(--weight-normal);
  color: var(--color-neutral-700);
  outline: none;
  transition: border-color var(--transition-default), box-shadow var(--transition-default);
}

.share-dialog__input::placeholder {
  color: var(--color-neutral-400);
}

.share-dialog__input--active {
  border-color: var(--color-neutral-400);
}

.share-dialog__input:focus {
  border-color: var(--color-border-focus);
  box-shadow: 0 0 0 3px rgba(5, 36, 116, 0.12);
}

/* ── Suggestion chips ── */
.suggestions {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  gap: 8px;
  padding: 10px 20px 0;
  flex-shrink: 0;
}

/* ── Results dropdown (anchored to the search input) ── */
.search-anchor {
  position: relative;
}

.results-dropdown {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  right: 0;
  z-index: 20;
  display: flex;
  flex-direction: column;
  gap: 2px;
  max-height: 280px;
  overflow-y: auto;
  padding: 4px;
  background: var(--color-neutral-0);
  border: 1px solid #dddddd; /* boundary comes from the shadow, not the border */
  border-radius: var(--radius-lg);
  box-shadow:
    0 1px 2px rgba(0, 0, 0, 0.04),
    0 4px 12px rgba(0, 0, 0, 0.06);
  scrollbar-width: thin;
  scrollbar-color: #dddddd transparent;
}

.results-dropdown::-webkit-scrollbar        { width: 4px; }
.results-dropdown::-webkit-scrollbar-track  { background: transparent; }
.results-dropdown::-webkit-scrollbar-thumb  { background: #dddddd; border-radius: 999px; }

.results-dropdown__option {
  display: block;
  width: 100%;
  padding: 0;
  background: transparent;
  border-radius: var(--radius-lg);
  text-align: left;
  cursor: pointer;
  transition: background var(--transition-default);
}

.results-dropdown__option:hover,
.results-dropdown__option:focus-visible {
  background: #f5f5f5;
}

/* Already added — shown for context, but not selectable. Keeps the focus ring
   while suppressing the hover/focus fill, which would read as selectable (a11y #15). */
.results-dropdown__option--disabled,
.results-dropdown__option--disabled:hover,
.results-dropdown__option--disabled:focus-visible {
  background: transparent;
  cursor: default;
}

/* Keyboard-active option. Focus stays in the input (APG combobox), so the
   option carries its own indicator — the same 2px ring used everywhere else,
   inset so it can't clip against the dropdown's scroll edges (a11y #4). */
.results-dropdown__option--active {
  background: #f5f5f5;
  outline: 2px solid var(--color-border-focus);
  outline-offset: -2px;
}

/* Already-added rows keep the ring but not the fill, which would read as
   selectable (a11y #15) */
.results-dropdown__option--disabled.results-dropdown__option--active {
  background: transparent;
}

.results-dropdown__empty {
  padding: 16px 10px;
  font-size: var(--text-sm);
  color: var(--color-neutral-400);
  text-align: center;
}

/* ── Scrollable results / shared-with container ── */
.share-dialog__results {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1 0 0;
  min-height: 0;
  overflow-y: auto;
  /* Horizontal padding is the dialog's gutter, not a smaller one: the rows
     inside carry no padding of their own, so the list — box, highlight and
     content alike — lines up with the search field above it. */
  padding: 20px 20px 20px;
  scrollbar-width: thin;
  scrollbar-color: #939393 #f5f5f5;
}

.share-dialog__results::-webkit-scrollbar {
  width: 4px;
}

.share-dialog__results::-webkit-scrollbar-track {
  background: #f5f5f5;
  border-radius: 2px;
}

.share-dialog__results::-webkit-scrollbar-thumb {
  background: #939393;
  border-radius: 2px;
}

/* ── View rails (narrow layout, advanced mode) ──
   The switch sits on the edge the other view went out by, not above the
   content: a vertical rail costs the dialog 44px of *width*, where a tab bar
   costs it 44px of height — and height is what the permissions table is
   always short of. Exactly one rail is on screen at a time, and it is always
   the view you are not in, so the pair reads as two rooms side by side
   rather than as a control panel. */
.view-rail {
  flex: 0 0 44px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 16px 0;
  /* The same tint as the selection chips and the count pills. The whole point
     of this variant is that the other view announces itself, so the rail has
     to read as a surface you can go to, not as a label in the margin. */
  background: var(--color-brand-50);
  color: var(--color-brand-600);
  cursor: pointer;
  transition: background var(--transition-default);
}

/* The rail is the other view's edge, peeking in — so the seam goes on the
   side that faces the view you are looking at */
.view-rail--left  { border-right: 1px solid var(--color-brand-100); }
.view-rail--right { border-left:  1px solid var(--color-brand-100); }

.view-rail:hover {
  background: var(--color-brand-100);
}

.view-rail:focus-visible {
  outline: 2px solid var(--color-border-focus);
  outline-offset: -3px;
}

/* Only the label turns; the chevron and the count stay upright and legible.
   Latin vertical text reads bottom-to-top on a left edge and top-to-bottom
   on a right one, which is also the direction each rail sends you. */
.view-rail__label {
  writing-mode: vertical-rl;
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  letter-spacing: 0.01em;
  white-space: nowrap;
}

.view-rail--left .view-rail__label {
  transform: rotate(180deg);
}

/* The glyph inside IconChevronDown is small for its 16px box, which is lost
   at the end of a 44px rail — scale the whole SVG rather than the box */
.view-rail__icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}

.view-rail__icon--left  { transform: rotate(90deg); }
.view-rail__icon--right { transform: rotate(-90deg); }

.view-rail__count {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 20px;
  height: 18px;
  padding: 0 6px;
  background: var(--color-neutral-0);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  line-height: 1;
  color: var(--color-brand-600);
}

.view-rail:hover .view-rail__count {
  background: var(--color-neutral-0);
}

/* ── Section header (shared by results + shared-with) ── */
.share-dialog__section-header {
  /* Already on the gutter — the results container provides it */
  padding: 0;
  min-height: 18px;
  display: flex;
  align-items: center;
  gap: var(--space-2);
  flex-shrink: 0;
}

.share-dialog__section-label {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  color: var(--color-neutral-700);
  white-space: nowrap;
}

.share-dialog__list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.share-dialog__no-results {
  padding: 16px 10px;
  font-size: var(--text-sm);
  color: var(--color-neutral-400);
  text-align: center;
}

/* ── Empty state ── */
.share-dialog__list-area {
  flex: 1 0 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 10px;
  width: 100%;
}

.share-dialog__empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-2);
  width: 100%;
  padding: 0 64px;
  text-align: center;
}

.share-dialog__empty-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: var(--color-neutral-50);
  border-radius: var(--radius-full);
  color: var(--color-neutral-400);
  flex-shrink: 0;
}

.share-dialog__empty-text {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.share-dialog__empty-title {
  font-size: var(--text-sm);
  font-weight: var(--weight-bold);
  line-height: 20px;
  color: var(--color-neutral-700);
}

.share-dialog__empty-body {
  font-size: var(--text-sm);
  font-weight: var(--weight-normal);
  line-height: 20px;
  color: var(--color-neutral-500);
}

/* ── Footer ── */
.share-dialog__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 16px 20px 20px;
  flex-shrink: 0;
  background: var(--color-neutral-0);
  border-top: 1px solid transparent;
  transition: border-color 120ms ease;
}

.share-dialog__footer--bordered {
  border-top-color: #f5f5f5;
}

.share-dialog__footer-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* ── Advanced options link button ── */
.share-dialog__link {
  background: transparent;
  padding: 0 2px;
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  color: var(--color-brand-600);
  text-decoration: underline;
  text-decoration-color: transparent;
  text-underline-offset: 2px;
  transition: text-decoration-color var(--transition-default);
  cursor: pointer;
}

.share-dialog__link:hover {
  text-decoration-color: currentColor;
}

.share-dialog__link--disabled {
  color: #c3c3c3;
  cursor: not-allowed;
}

.share-dialog__link--disabled:hover {
  text-decoration-color: transparent;
}

/* ── Buttons ── */
.share-dialog__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  min-width: 102px;
  padding: 0 12px;
  border-radius: var(--radius-lg);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  transition: background var(--transition-default), border-color var(--transition-default),
    color var(--transition-default);
}

.share-dialog__btn--secondary {
  background: transparent;
  border: 1px solid var(--color-brand-100);
  color: var(--color-brand-600);
}

.share-dialog__btn--secondary:hover {
  background: var(--color-brand-50);
  border-color: var(--color-brand-200);
}

.share-dialog__btn--primary {
  background: var(--color-brand-600);
  border: 1px solid var(--color-brand-600);
  color: var(--color-neutral-0);
}

.share-dialog__btn--primary:hover {
  background: var(--color-brand-700);
  border-color: var(--color-brand-700);
}

/* ── Responsive ──────────────────────────────────────────────────────
   One dialog, two layouts.

   ≥1112px  the permissions panel sits beside the recipient list.
            440 (list) + 608 (panel) + 64 (stage padding) = 1112.
   <1112px  the panel *replaces* the list — a drill-down, with a back
            control in the panel header. Never two scroll areas, and
            never a long list between you and the table.
   ≤540px   the dialog fills the stage like a sheet and the footer
            stacks, with the buttons full width.                       */

@media (max-width: 1111px) {
  /* Advanced options swaps the views instead of widening the dialog: the
     panel replaces the recipient list rather than sitting beside it, so
     reaching it never means scrolling past the recipients. */
  .share-dialog--expanded {
    width: 488px;
  }

  /* The 440px column is only meaningful *beside* the panel. Here the body is
     the whole dialog, so let it fill — otherwise it keeps the width it had
     next to a panel that is no longer there, and leaves 48px of dead space
     down the right-hand side. */
  .share-dialog--expanded .share-dialog__body {
    flex: 1 0 0;
    width: auto;
  }

  /* The panel arrives from the right, like a drill-down */
  .panel-enter-from,
  .panel-leave-to {
    transform: translateX(24px);
  }
}

@media (max-width: 540px) {
  .share-dialog,
  .share-dialog--expanded {
    width: 100%;
    height: 100%;
  }

  .share-dialog__header-inner { padding: 16px 16px 4px; }
  .share-dialog__subtitle     { padding: 8px 16px 0; }
  .share-dialog__search       { padding: 0 16px; }
  .suggestions                { padding: 10px 16px 0; }
  .view-rail                  { flex-basis: 36px; gap: 8px; }
  .share-dialog__results      { padding: 16px 16px 16px; }
  .share-dialog__footer       { padding: 12px 16px 16px; }

  /* Footer stacks. DOM order is kept — the link reads first, as it does
     on wide screens — so focus order still follows what is on screen. */
  .share-dialog__footer {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
  }

  .share-dialog__link {
    /* 44px tall target now that it is on its own row (SC 2.5.8) */
    align-self: flex-start;
    min-height: 44px;
    display: inline-flex;
    align-items: center;
  }

  .share-dialog__footer-actions .share-dialog__btn {
    flex: 1 1 0;
    min-width: 0;
  }
}
</style>

<!-- Unscoped: tooltip is teleported to <body> -->
<style>
.adv-tooltip {
  position: fixed;
  z-index: 300;
  transform: translateY(-100%);
  max-width: 220px;
  background: #212121;
  color: #ffffff;
  font-size: 12px;
  line-height: 1.4;
  padding: 6px 8px;
  border-radius: 4px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.20);
}
</style>
