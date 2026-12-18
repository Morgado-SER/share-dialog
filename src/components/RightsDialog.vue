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
        Select users and grant rights for recipients.
      </p>
    </div>

    <!-- ── View switch (narrow layout, advanced mode only) ──
         On a wide screen the two halves of advanced mode are a split view and
         need no navigation. There is no room for that here, so they become
         two named views — and naming both of them at once, permanently, is
         what makes the second one findable. A link pointing off to one side
         reads as a label; a tab you are not standing on reads as a place. -->
    <div
      v-if="tabsVisible"
      class="share-dialog__tabs"
      role="tablist"
      aria-label="Rights views"
    >
      <button
        v-for="tab in tabs"
        :key="tab.key"
        :id="`${uid}-tab-${tab.key}`"
        ref="tabRefs"
        type="button"
        role="tab"
        class="share-dialog__tab"
        :class="{ 'share-dialog__tab--active': narrowView === tab.key }"
        :aria-selected="narrowView === tab.key"
        :aria-controls="`${uid}-view-${tab.key}`"
        :tabindex="narrowView === tab.key ? 0 : -1"
        @click="selectView(tab.key)"
        @keydown="onTabKeydown"
      >
        {{ tab.label }}
      </button>
    </div>

    <!-- ── Main (row layout: left body + optional right panel) ── -->
    <div class="share-dialog__main">

      <!-- Left: search + results -->
      <div
        v-show="showList"
        :id="`${uid}-view-recipients`"
        class="share-dialog__body"
        :role="tabsVisible ? 'tabpanel' : null"
        :aria-labelledby="tabsVisible ? `${uid}-tab-recipients` : null"
      >

        <!-- Search field — results appear in a dropdown anchored to the input -->
        <div class="share-dialog__search">
          <label :for="inputId" class="share-dialog__label">
            Search recipients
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
            <span class="share-dialog__section-label">Rights granted:</span>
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
          :role="tabsVisible ? 'tabpanel' : null"
          :aria-labelledby="tabsVisible ? `${uid}-tab-permissions` : null"
          :selected-recipients="selectedRecipients"
          :permissions="combinedPermissions"
          :swapped="swapped"
          @toggle="togglePermission"
          :bulk="bulkVariant"
          @set-column="setColumn"
          @clear-all="clearAll"
          @apply-preset="applyPreset"
          @deselect="handleSelect"
          @show-recipients="selectView('recipients', { focusTab: true })"
        />
      </Transition>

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
        {{ advancedMode ? 'Hide permissions view' : 'Show permissions view' }}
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

    <!-- Tooltip for the disabled "Permissions view" link -->
    <Teleport to="body">
      <div
        v-if="advTip.visible.value"
        class="adv-tooltip"
        :style="advTip.style.value"
        @mouseenter="advTip.cancelHide()"
        @mouseleave="advTip.hide()"
      >
        Please add recipients to get access to the permissions view
      </div>
    </Teleport>

  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'
import IconClose        from './icons/IconClose.vue'
import IconUser         from './icons/IconUser.vue'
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
  /** Prototype only: which "select all" study the permissions table shows */
  bulkVariant: { type: String, default: 'menu' },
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
const tabRefs    = ref([])

/** The view switch exists only where the two halves can't both be on screen */
const tabsVisible = computed(() => narrow.value && advancedMode.value)

/* Two fixed places, named and nothing more. A count on a tab answers a
   question the view it names is about to answer anyway, and here both
   numbers are already said in full a line below: the recipient list's
   section header counts the rows, the panel heading counts the selection. */
const tabs = [
  { key: 'recipients',  label: 'Recipients'  },
  { key: 'permissions', label: 'Permissions' },
]

/** True when the panel has taken over the dialog rather than sitting beside it */
const swapped  = computed(() => narrow.value && advancedMode.value && narrowView.value === 'permissions')
const showPanel = computed(() => advancedMode.value && (!narrow.value || narrowView.value === 'permissions'))
const showList  = computed(() => !advancedMode.value || !narrow.value || narrowView.value === 'recipients')

/**
 * Switch views.
 *
 * Focus stays on the tab, as it does in any tab set — `aria-selected` is what
 * carries the change, so no status announcement is needed and none is made.
 * `focusTab` is for the callers that aren't a tab themselves, such as the
 * strip's "+N more": they move the view, so they must move focus onto it too
 * or focus is left pointing at something that has just gone (SC 2.4.3).
 */
function selectView(key, { focusTab = false } = {}) {
  narrowView.value = key
  if (!focusTab) return
  nextTick(() => tabRefs.value[tabs.findIndex(t => t.key === key)]?.focus())
}

/* Roving tabindex: only the selected tab is a tab stop, and the arrow keys
   move between them (WAI-ARIA tabs pattern, automatic activation). */
function onTabKeydown(e) {
  const step = { ArrowRight: 1, ArrowLeft: -1 }[e.key]
  const list = tabs

  if (step !== undefined) {
    e.preventDefault()
    const i = list.findIndex(t => t.key === narrowView.value)
    selectView(list[(i + step + list.length) % list.length].key, { focusTab: true })
  } else if (e.key === 'Home' || e.key === 'End') {
    e.preventDefault()
    selectView((e.key === 'Home' ? list[0] : list[list.length - 1]).key, { focusTab: true })
  }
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
        `Permissions view opened for ${recipients.value[0].name}. Recipients and Permissions are now two tabs.`
      // The tab bar has only just appeared — put the caret on it, so the
      // switch is the next thing reached rather than something to go hunting
      // for behind the table.
      nextTick(() => tabRefs.value[1]?.focus())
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

// ── "Select all" studies ───────────────────────────────────────────
// Each applies to every permission and every selected recipient, and says
// what it did in the status region — a bulk change must never be silent.
const COLUMN_LABEL = { allow: 'Allow', deny: 'Deny', delegate: 'Delegate' }

function setColumn(column, value) {
  for (const r of selectedRecipients.value) {
    for (const p of r.customPerms) p[column] = value
  }
  const n = combinedPermissions.value.length
  statusMessage.value = `${COLUMN_LABEL[column]} ${value ? 'selected' : 'cleared'} for all ${n} permissions`
}

function clearAll() {
  for (const r of selectedRecipients.value) {
    for (const p of r.customPerms) { p.allow = false; p.deny = false; p.delegate = false }
  }
  statusMessage.value = 'All permissions cleared'
}

function applyPreset(level) {
  const tpl = getPermissionTemplate(level)
  for (const r of selectedRecipients.value) {
    r.customPerms = tpl.map(p => ({ ...p }))
    r.permission  = level
  }
  statusMessage.value = `${level} applied`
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

/* ── View switch (narrow layout, advanced mode) ──
   Two equal halves of the dialog's width, so neither reads as the primary
   one and the pair reads as a switch rather than as a button with a label
   next to it. The selected tab is marked by the underline *and* by weight
   and colour, so it survives a greyscale print and a colour deficiency. */
.share-dialog__tabs {
  display: flex;
  flex-shrink: 0;
  margin: 8px 20px 0;
  /* The house divider weight — the active underline carries the state, so
     the track only has to say "these two belong to one strip" */
  border-bottom: 1px solid var(--color-neutral-100);
}

.share-dialog__tab {
  flex: 1 1 0;
  min-width: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  /* 44px of target for a 37px-looking control (SC 2.5.8) */
  min-height: 44px;
  padding: 0 8px;
  background: transparent;
  border-bottom: 2px solid transparent;
  margin-bottom: -1px;
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  color: var(--color-neutral-600);
  white-space: nowrap;
  cursor: pointer;
  transition: color var(--transition-default), border-color var(--transition-default);
}

.share-dialog__tab:hover {
  color: var(--color-neutral-800);
}

.share-dialog__tab--active {
  color: var(--color-brand-600);
  border-bottom-color: var(--color-brand-600);
}

.share-dialog__tab:focus-visible {
  outline: 2px solid var(--color-border-focus);
  outline-offset: -3px;
  border-radius: var(--radius-sm);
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
  .share-dialog__tabs         { margin: 8px 16px 0; }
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
