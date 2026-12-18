<template>
  <div
    class="share-item"
    :class="[
      `share-item--${type.toLowerCase()}`,
      {
        'share-item--selected': selected,
        'share-item--clickable': type === 'Tertiary' && advanced,
      },
    ]"
    @click="type === 'Tertiary' && advanced && emit('select')"
  >
    <!-- Left: checkbox (advanced mode) + avatar + text -->
    <div class="share-item__left">
      <button
        v-if="type === 'Tertiary' && advanced"
        type="button"
        class="share-item__checkbox"
        :class="{ 'share-item__checkbox--checked': selected }"
        :aria-pressed="selected"
        :aria-label="`Select ${name}`"
        @click.stop="emit('select')"
      >
        <svg v-if="selected" width="10" height="8" viewBox="0 0 10 8" fill="none">
          <path d="M1 4L3.5 6.5L9 1" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

      <AvatarItem
        :type="avatarType"
        :src="avatarSrc"
        :name="name"
      />

      <div class="share-item__info">
        <p class="share-item__name">{{ name }}</p>
        <div class="share-item__meta">
          <span v-if="tag" class="share-item__badge" :class="{ 'share-item__badge--external': tagVariant === 'external' }">{{ tag }}</span>
          <span
            ref="subRef"
            class="share-item__sub"
            :tabindex="subTextTabIndex"
            @mouseenter="onSubHover"
            @mouseleave="subTip.hide()"
            @focus="onSubHover"
            @blur="subTip.hideNow()"
          >{{ subText }}</span>
        </div>
      </div>
    </div>

    <!-- Right: action button -->
    <div class="share-item__action" @click.stop>
      <!-- Permission dropdown trigger (Tertiary, or already-added search result) -->
      <button
        v-if="(type === 'Tertiary' || added) && permissionControl"
        ref="permBtnRef"
        type="button"
        class="share-item__btn share-item__btn--permission"
        aria-haspopup="menu"
        :aria-expanded="showDropdown"
        :aria-controls="showDropdown ? menuId : null"
        :aria-label="`Permission for ${name} — ${permission}`"
        @click.stop="toggleDropdown"
        @keydown="onTriggerKeydown"
      >
        <span>{{ permission }}</span>
        <IconChevronDown />
      </button>

      <!-- Delete icon button — revealed on row hover; may sit alongside the
           permission control -->
      <button
        v-if="deletable"
        type="button"
        class="share-item__delete"
        aria-label="Remove"
        @click.stop="emit('remove')"
        @mouseenter="onDeleteHover"
        @mouseleave="deleteTip.hide()"
        @focus="onDeleteHover"
        @blur="deleteTip.hideNow()"
      >
        <IconTrash />
      </button>

      <!-- Already-added search result (no permission control) -->
      <span v-if="added && !permissionControl && !deletable" class="share-item__added">Already added</span>

      <!-- Secondary: outlined Add button -->
      <button
        v-if="type === 'Secondary' && !added && !hideAction && !deletable"
        type="button"
        class="share-item__btn share-item__btn--add"
        @click="emit('add')"
      >
        Add
      </button>
    </div>
  </div>

  <!-- Sub-text tooltip — only shown when text is truncated -->
  <Teleport to="body">
    <div
      v-if="subTip.visible.value"
      class="share-tooltip"
      :style="subTip.style.value"
      @mouseenter="subTip.cancelHide()"
      @mouseleave="subTip.hide()"
    >{{ subText }}</div>
  </Teleport>

  <!-- Delete button tooltip -->
  <Teleport to="body">
    <div
      v-if="deleteTip.visible.value"
      class="share-tooltip"
      :style="deleteTip.style.value"
      @mouseenter="deleteTip.cancelHide()"
      @mouseleave="deleteTip.hide()"
    >Remove</div>
  </Teleport>

  <!-- Permission dropdown — teleported to body to escape overflow clipping -->
  <Teleport to="body">
    <div
      v-if="showDropdown"
      :id="menuId"
      ref="menuRef"
      class="perm-dropdown"
      :style="dropdownStyle"
      role="menu"
      :aria-label="`Permission for ${name}`"
      @click.stop
      @keydown="onMenuKeydown"
    >
      <!-- Permission options -->
      <div class="perm-dropdown__options">
        <button
          v-for="perm in permissionOptions"
          :key="perm"
          type="button"
          class="perm-dropdown__option"
          :class="{ 'perm-dropdown__option--active': perm === permission }"
          role="menuitemradio"
          :aria-checked="perm === permission"
          tabindex="-1"
          @click="selectPermission(perm)"
        >
          <span class="perm-dropdown__option-label">{{ perm }}</span>
          <IconCheck v-if="perm === permission" class="perm-dropdown__check" />
        </button>
      </div>

      <!-- Remove — omitted when the row already has a delete icon -->
      <template v-if="!deletable">
        <div class="perm-dropdown__divider" />

        <div class="perm-dropdown__remove-container">
          <button
            type="button"
            class="perm-dropdown__remove"
            role="menuitem"
            tabindex="-1"
            @click="removeRecipient"
          >
            Remove
          </button>
        </div>
      </template>
    </div>
  </Teleport>
</template>

<script setup>
import { ref, watch, nextTick, onMounted, onBeforeUnmount } from 'vue'
import AvatarItem      from './AvatarItem.vue'
import IconChevronDown from './icons/IconChevronDown.vue'
import IconCheck       from './icons/IconCheck.vue'
import IconTrash       from './icons/IconTrash.vue'
import { useTooltip }  from '../composables/useTooltip.js'

const props = defineProps({
  type: {
    type: String,
    default: 'Secondary',
    validator: v => ['Tertiary', 'Secondary'].includes(v),
  },
  selected:   { type: Boolean, default: false },
  added:      { type: Boolean, default: false },
  advanced:   { type: Boolean, default: false },
  permissionControl: { type: Boolean, default: true },
  // Default list; a dialog may pass its own shorter/longer set
  permissionOptions: {
    type: Array,
    default: () => ['Read/display', 'Write/modify', 'Full access', 'Custom'],
  },
  deletable:  { type: Boolean, default: false },
  hideAction: { type: Boolean, default: false },
  name:       { type: String,  default: 'Name' },
  subText:    { type: String,  default: '' },
  /**
   * Whether a truncated sub-text may take focus so a keyboard user can reveal
   * it (a11y #17). Pass false inside a listbox option, which must not contain
   * focusable descendants.
   */
  subTextFocusable: { type: Boolean, default: true },
  tag:        { type: String,  default: null },
  /** 'external' gives the badge the orange treatment */
  tagVariant: { type: String,  default: null },
  permission: { type: String,  default: 'Read/display' },
  avatarType: { type: String,  default: 'User' },
  avatarSrc:  { type: String,  default: '' },
})

const emit = defineEmits(['select', 'add', 'update:permission', 'remove'])

// ── Sub-text truncation tooltip (a11y #17) ──
// Shown on hover and on keyboard focus; see useTooltip for the SC 1.4.13 rules
const subRef = ref(null)
const subTip = useTooltip()

const isTruncated = () => {
  const el = subRef.value
  return !!el && el.scrollWidth > el.clientWidth
}

function onSubHover() {
  if (isTruncated()) subTip.show(subRef.value)
}

/**
 * Only a truncated value is worth focusing, and only outside a listbox option —
 * an option must not contain its own tab stops. Recomputed whenever the text or
 * the layout changes, since truncation depends on the rendered width.
 */
const subTextTabIndex = ref(undefined)

function refreshSubTextTabIndex() {
  subTextTabIndex.value = props.subTextFocusable && isTruncated() ? 0 : undefined
}

let resizeObserver = null

onMounted(() => {
  nextTick(refreshSubTextTabIndex)
  if (typeof ResizeObserver !== 'undefined' && subRef.value) {
    resizeObserver = new ResizeObserver(refreshSubTextTabIndex)
    resizeObserver.observe(subRef.value)
  }
})
onBeforeUnmount(() => resizeObserver?.disconnect())
watch(() => props.subText, () => nextTick(refreshSubTextTabIndex))

// ── Delete button tooltip (a11y #16) ──
const deleteTip = useTooltip()

function onDeleteHover(e) {
  deleteTip.show(e.currentTarget)
}

// ── Permission menu ──
// ARIA APG menu button. The popup mixes permission choices with a Remove
// action, so it is a menu rather than a listbox: the permissions are
// menuitemradio, Remove is a plain menuitem, and focus moves into the menu.
const showDropdown  = ref(false)
const dropdownStyle = ref({})
const permBtnRef    = ref(null)
const menuRef       = ref(null)

const uid    = Math.random().toString(36).slice(2, 8)
const menuId = `perm-menu-${uid}`

/** Every item in the menu, in visual order — permissions then Remove */
const menuItems = () =>
  menuRef.value ? [...menuRef.value.querySelectorAll('[role^="menuitem"]')] : []

/** Move focus by index, wrapping at both ends */
function focusItem(i) {
  const items = menuItems()
  if (items.length === 0) return
  items[(i + items.length) % items.length].focus()
}

/**
 * @param {'checked'|'first'|'last'} start which item takes focus on open
 */
function openDropdown(start = 'checked') {
  const rect = permBtnRef.value.getBoundingClientRect()
  dropdownStyle.value = {
    top:   `${rect.bottom + 4}px`,
    right: `${window.innerWidth - rect.right}px`,
  }
  showDropdown.value = true
  nextTick(() => {
    document.addEventListener('click', closeOnOutsideClick, { once: true })
    if (start === 'last')  return focusItem(-1)
    if (start === 'first') return focusItem(0)
    const i = props.permissionOptions.indexOf(props.permission)
    focusItem(i === -1 ? 0 : i)
  })
}

function closeDropdown({ returnFocus = false } = {}) {
  showDropdown.value = false
  document.removeEventListener('click', closeOnOutsideClick)
  // Focus must not be left on an element that is about to be removed
  if (returnFocus) nextTick(() => permBtnRef.value?.focus())
}

function closeOnOutsideClick() {
  closeDropdown()
}

function toggleDropdown() {
  if (showDropdown.value) closeDropdown()
  else openDropdown()
}

function onTriggerKeydown(e) {
  if (!['ArrowDown', 'ArrowUp', 'Enter', ' '].includes(e.key)) return
  // Suppress the native button activation, so Enter/Space don't also click
  e.preventDefault()
  if (showDropdown.value) focusItem(e.key === 'ArrowUp' ? -1 : 0)
  else openDropdown(e.key === 'ArrowUp' ? 'last' : 'checked')
}

function onMenuKeydown(e) {
  const items = menuItems()
  const i     = items.indexOf(document.activeElement)

  switch (e.key) {
    case 'ArrowDown': e.preventDefault(); focusItem(i + 1); break
    case 'ArrowUp':   e.preventDefault(); focusItem(i - 1); break
    case 'Home':      e.preventDefault(); focusItem(0); break
    case 'End':       e.preventDefault(); focusItem(-1); break
    case 'Escape':
      e.preventDefault()
      // Don't let the dialog's Escape handler close the dialog as well
      e.stopPropagation()
      closeDropdown({ returnFocus: true })
      break
    case 'Tab':
      // Let Tab carry on from the trigger, as if the menu had never opened
      closeDropdown({ returnFocus: true })
      break
    case 'Enter':
    case ' ':
      // Handled explicitly rather than left to the button's native activation,
      // so Space cannot scroll the page and the item fires exactly once
      e.preventDefault()
      items[i]?.click()
      break
  }
}

function selectPermission(perm) {
  emit('update:permission', perm)
  closeDropdown({ returnFocus: true })
}

function removeRecipient() {
  // The row is about to disappear, so there is no trigger to return focus to
  closeDropdown()
  emit('remove')
}

onBeforeUnmount(() => document.removeEventListener('click', closeOnOutsideClick))
</script>

<style scoped>
.share-item {
  display: flex;
  align-items: center;
  gap: 24px;
  height: 54px;
  /* The list container owns the gutter, so the row's box already lines up with
     the search field above it. This padding is the row's own breathing room —
     it keeps the hover and selected highlight off the avatar and the checkbox. */
  padding: 6px 10px;
  border-radius: var(--radius-lg);
  width: 100%;
  transition: background var(--transition-default);
}

.share-item--tertiary:hover,
.share-item--selected {
  background: #f5f5f5;
}

.share-item--clickable {
  cursor: pointer;
}

/* ── Selection checkbox (advanced mode) ── */
.share-item__checkbox {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  border: 1px solid var(--color-border);
  border-radius: 4px;
  background: #ffffff;
  flex-shrink: 0;
  cursor: pointer;
  transition: background 100ms ease, border-color 100ms ease;
}

.share-item__checkbox--checked {
  background: #052474;
  border-color: #052474;
}

/* ── Left section ── */
.share-item__left {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1;
  min-width: 0;
}

/* ── Info text ── */
.share-item__info {
  display: flex;
  flex-direction: column;
  gap: 3px;
  flex: 1;
  min-width: 0;
}

.share-item__name {
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  line-height: 17px;
  color: var(--color-neutral-700);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.share-item__meta {
  display: flex;
  align-items: center;
  gap: 6px;
}

.share-item__badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #e6e9f1;
  color: var(--color-brand-600);
  font-size: 12px;
  font-weight: var(--weight-normal);
  letter-spacing: 0.24px;
  border-radius: 6px;
  padding: 2px 4px;
  white-space: nowrap;
  flex-shrink: 0;
}

/* External recipient — orange so it reads differently from Group/Unit/Role.
   #8a3f00 on #fde6cc is ~6.4:1 */
.share-item__badge--external {
  background: #fde6cc;
  color: #8a3f00;
}

.share-item__sub {
  font-size: var(--text-sm);
  font-weight: var(--weight-normal);
  line-height: 17px;
  color: var(--color-neutral-500);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* ── Action buttons ── */
.share-item__action {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.share-item__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 28px;
  border-radius: var(--radius-sm);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  color: var(--color-brand-600);
  transition: background var(--transition-default), border-color var(--transition-default);
}

/* Permission dropdown trigger (Tertiary) — no border */
.share-item__btn--permission {
  gap: 4px;
  padding: 0 6px 0 8px;
  background: transparent;
}

.share-item__btn--permission:hover {
  background: #e5e5e5;
}

/* Add button (Secondary) — outlined */
.share-item__btn--add {
  padding: 0 8px;
  border: 1px solid #697cac;
  background: transparent;
}

.share-item__btn--add:hover {
  background: var(--color-brand-50);
}

/* Delete icon button — hidden until the row is hovered/focused */
.share-item__delete {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 3px;
  border-radius: var(--radius-sm);
  background: transparent;
  color: #d3200e;
  opacity: 0;
  transition: opacity var(--transition-default), background var(--transition-default);
  cursor: pointer;
}

.share-item:hover .share-item__delete,
.share-item__delete:focus-visible {
  opacity: 1;
}

.share-item__delete:hover {
  background: #e5e5e5;
}

/* "Already added" label (search results, Share dialog) */
.share-item__added {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  color: var(--color-neutral-500);
  white-space: nowrap;
}
</style>

<!-- Dropdown is teleported to <body> — must be unscoped -->
<style>
.perm-dropdown {
  position: fixed;
  z-index: 200;
  background: #ffffff;
  border: 1px solid #dddddd; /* boundary comes from the shadow, not the border */
  border-radius: 8px;
  /* Figma "Lighter Shadow" */
  box-shadow:
    0px 100px 84px 0px rgba(0, 0, 0, 0.05),
    0px 22.336px 18.762px 0px rgba(0, 0, 0, 0.03),
    0px 6.65px 5.586px 0px rgba(0, 0, 0, 0.02);
  min-width: 160px;
  overflow: hidden;
}

/* ── Permission options block ── */
.perm-dropdown__options {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 4px;
}

.perm-dropdown__option {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  height: 40px;
  padding: 8px 12px;
  border-radius: 4px;
  font-family: 'Figtree', ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: #212121;
  background: transparent;
  transition: background 100ms ease;
  white-space: nowrap;
}

.perm-dropdown__option:hover {
  background: #f0f0f0;
}

.perm-dropdown__option--active {
  background: #f3f4f8;
  color: #052474;
}

.perm-dropdown__option--active:hover {
  background: #eaecf3;
}

/* Keyboard focus inside the menu. The ring is inset so it cannot clip against
   the menu's rounded edge or its scroll bounds. */
.perm-dropdown__option:focus-visible,
.perm-dropdown__remove:focus-visible {
  outline: 2px solid var(--color-border-focus);
  outline-offset: -2px;
}

.perm-dropdown__option:focus-visible {
  background: #f0f0f0;
}

.perm-dropdown__remove:focus-visible {
  background: #fef2f0;
}

.perm-dropdown__option-label {
  flex: 1;
  text-align: left;
}

.perm-dropdown__check {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
  color: #052474;
}

/* ── Divider ── */
.perm-dropdown__divider {
  height: 1px;
  background: #f0f0f0;
}

/* ── Remove section — mirrors permissions block structure ── */
.perm-dropdown__remove-container {
  display: flex;
  flex-direction: column;
  gap: 2px;
  padding: 4px;
  width: 100%;
}

.perm-dropdown__remove {
  display: flex;
  align-items: center;
  width: 100%;
  height: 40px;
  padding: 8px 12px;
  border-radius: 4px;
  font-family: 'Figtree', ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: #d3200e;
  background: transparent;
  transition: background 100ms ease;
  white-space: nowrap;
}

.perm-dropdown__remove:hover {
  background: #fef2f0;
}
</style>
