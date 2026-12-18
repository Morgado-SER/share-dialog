<template>
  <!-- ARIA APG menu button, the same pattern as the permission menu in
       ShareItem: focus moves into the menu, ↑/↓/Home/End move within it,
       Escape and Tab close it and hand focus back to the trigger. -->
  <button
    ref="triggerRef"
    v-bind="$attrs"
    type="button"
    aria-haspopup="menu"
    :aria-expanded="open"
    :aria-controls="open ? menuId : null"
    @click.stop="toggle"
    @keydown="onTriggerKeydown"
  >
    <slot :open="open" />
  </button>

  <Teleport to="body">
    <div
      v-if="open"
      :id="menuId"
      ref="menuRef"
      class="action-menu"
      :style="menuStyle"
      role="menu"
      :aria-label="label"
      @click.stop
      @keydown="onMenuKeydown"
    >
      <template v-for="(item, i) in items" :key="item.key">
        <div v-if="item.separator && i > 0" class="action-menu__divider" role="separator" />
        <button
          type="button"
          class="action-menu__item"
          :class="{ 'action-menu__item--checked': item.checked, 'action-menu__item--disabled': item.disabled }"
          :role="item.checked === undefined ? 'menuitem' : 'menuitemcheckbox'"
          :aria-checked="item.checked === undefined ? null : item.checked"
          :aria-disabled="item.disabled ? 'true' : null"
          tabindex="-1"
          @click="choose(item)"
        >
          <span class="action-menu__label">
            {{ item.label }}
            <span v-if="item.hint" class="action-menu__hint">{{ item.hint }}</span>
          </span>
          <IconCheck v-if="item.checked" class="action-menu__check" />
        </button>
      </template>
    </div>
  </Teleport>
</template>

<script>
/* Shared by every ActionMenu on the page: only one menu is open at a time.
   Each trigger stops its click from bubbling (so the same click doesn't
   immediately count as "outside" and close it), which also means no other
   menu ever hears about it. Opening one therefore closes the previous one
   explicitly. */
let closeActive = null
</script>

<script setup>
import { ref, nextTick, onBeforeUnmount } from 'vue'
import IconCheck from './icons/IconCheck.vue'

defineOptions({ inheritAttrs: false })

const props = defineProps({
  /** `{ key, label, hint?, checked?, disabled?, separator? }` — `checked` makes it a
   *  menuitemcheckbox; `separator` draws a divider above the item */
  items: { type: Array, required: true },
  /** Accessible name of the menu itself */
  label: { type: String, required: true },
  /** Which edge of the trigger the menu lines up with */
  align: { type: String, default: 'right', validator: v => ['left', 'right'].includes(v) },
})

const emit = defineEmits(['select'])

const open       = ref(false)
const menuStyle  = ref({})
const triggerRef = ref(null)
const menuRef    = ref(null)
const menuId     = `action-menu-${Math.random().toString(36).slice(2, 8)}`

const menuItems = () => (menuRef.value ? [...menuRef.value.querySelectorAll('[role^="menuitem"]')] : [])

function focusItem(i) {
  const items = menuItems()
  if (items.length) items[(i + items.length) % items.length].focus()
}

function show(start = 0) {
  if (closeActive && closeActive !== close) closeActive()
  closeActive = close
  const r = triggerRef.value.getBoundingClientRect()
  menuStyle.value = props.align === 'right'
    ? { top: `${r.bottom + 4}px`, right: `${window.innerWidth - r.right}px` }
    : { top: `${r.bottom + 4}px`, left: `${r.left}px` }
  open.value = true
  nextTick(() => {
    document.addEventListener('click', onOutside)
    focusItem(start)
  })
}

function close({ returnFocus = false } = {}) {
  open.value = false
  if (closeActive === close) closeActive = null
  document.removeEventListener('click', onOutside)
  if (returnFocus) nextTick(() => triggerRef.value?.focus())
}

function onOutside() { close() }
function toggle() { open.value ? close() : show() }

function onTriggerKeydown(e) {
  if (!['ArrowDown', 'ArrowUp', 'Enter', ' '].includes(e.key)) return
  e.preventDefault()
  show(e.key === 'ArrowUp' ? -1 : 0)
}

function onMenuKeydown(e) {
  const items = menuItems()
  const i = items.indexOf(document.activeElement)
  switch (e.key) {
    case 'ArrowDown': e.preventDefault(); focusItem(i + 1); break
    case 'ArrowUp':   e.preventDefault(); focusItem(i - 1); break
    case 'Home':      e.preventDefault(); focusItem(0); break
    case 'End':       e.preventDefault(); focusItem(-1); break
    case 'Escape':
      e.preventDefault()
      e.stopPropagation() // don't close the dialog as well
      close({ returnFocus: true })
      break
    case 'Tab':
      close({ returnFocus: true })
      break
    case 'Enter':
    case ' ':
      e.preventDefault()
      items[i]?.click()
      break
  }
}

function choose(item) {
  // Disabled items stay focusable (so arrow keys and screen readers still
  // find them and read why) but do nothing and leave the menu open.
  if (item.disabled) return
  emit('select', item.key)
  close({ returnFocus: true })
}

onBeforeUnmount(() => {
  document.removeEventListener('click', onOutside)
  if (closeActive === close) closeActive = null
})
</script>

<style scoped>
/* Same surface as the permission menu in ShareItem */
.action-menu {
  position: fixed;
  z-index: 200;
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 200px;
  padding: 4px;
  background: #ffffff;
  border: 1px solid #dddddd;
  border-radius: 8px;
  box-shadow:
    0px 100px 84px 0px rgba(0, 0, 0, 0.05),
    0px 22.336px 18.762px 0px rgba(0, 0, 0, 0.03),
    0px 6.65px 5.586px 0px rgba(0, 0, 0, 0.02);
}

.action-menu__item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  width: 100%;
  min-height: 40px;
  padding: 8px 12px;
  border-radius: 4px;
  background: transparent;
  font-family: 'Figtree', ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: #212121;
  text-align: left;
  cursor: pointer;
  transition: background 100ms ease;
}

.action-menu__item:hover { background: #f0f0f0; }

.action-menu__item--disabled,
.action-menu__item--disabled:hover { background: transparent; color: #939393; cursor: default; }
.action-menu__item--disabled .action-menu__hint { color: #939393; }

.action-menu__item--checked { background: #f3f4f8; color: #052474; }
.action-menu__item--checked:hover { background: #eaecf3; }

.action-menu__item:focus-visible {
  outline: 2px solid var(--color-border-focus);
  outline-offset: -2px;
  background: #f0f0f0;
}

.action-menu__label { display: flex; flex-direction: column; gap: 2px; }
.action-menu__hint  { font-size: 12px; color: #757575; }

.action-menu__check { width: 24px; height: 24px; flex-shrink: 0; color: #052474; }

.action-menu__divider { height: 1px; margin: 2px -4px; background: #f0f0f0; }
</style>
