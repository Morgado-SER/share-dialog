<script setup>
/**
 * DsTabs — the design system's Tabs component.
 *
 * Ported from DS 12.4, `Tabs` (node 514:1728), **WebCube** variant, size `md`.
 * Both of the DS's `Background` types are here as the `background` prop, because
 * they are genuinely different controls:
 *
 *   background: false  bare labels in a row, 20px apart. No track, no underline.
 *                      The selected one is Medium weight in WebCube Primary;
 *                      every other one is Regular in Dark Gray.
 *
 *   background: true   the same labels inside a white card (8px radius, soft
 *                      shadow), each tab padded 16px either side. The selected
 *                      one is tinted with WebCube Primary at 10%, hover at 5%.
 *
 * Nothing here is invented: the measurements, colours and weights come straight
 * from the component's Figma variants. What the DS does *not* specify is the
 * keyboard behaviour, so that follows the WAI-ARIA tabs pattern with automatic
 * activation — one tab stop for the whole set, arrows to move between them.
 *
 * The DS's optional count chip on the active tab is deliberately not ported:
 * the Rights dialog states both counts in full a line below the bar.
 */
import { ref, computed, nextTick } from 'vue'

const props = defineProps({
  /** `[{ key, label }]` — order is the tab order */
  tabs:       { type: Array,  required: true },
  /** `key` of the selected tab */
  modelValue: { type: String, required: true },
  /** DS `Background` variant: false = bare labels, true = tabs in a white card */
  background: { type: Boolean, default: false },
  /** Names the set for screen readers, e.g. "Rights views" */
  ariaLabel:  { type: String,  required: true },
  /** Prefix for the tab ids, so `aria-controls` can point at the panels */
  idPrefix:   { type: String,  required: true },
})

const emit = defineEmits(['update:modelValue'])

const tabRefs = ref([])
const indexOf = key => props.tabs.findIndex(t => t.key === key)

function select(key, { focus = false } = {}) {
  if (key !== props.modelValue) emit('update:modelValue', key)
  if (focus) nextTick(() => tabRefs.value[indexOf(key)]?.focus())
}

/* Roving tabindex: only the selected tab is a tab stop, and the arrow keys move
   between them, selecting as they go (automatic activation — the panels are
   already in the DOM, so there is nothing to wait for). */
function onKeydown(e) {
  const step = { ArrowRight: 1, ArrowLeft: -1 }[e.key]
  const list = props.tabs
  if (step !== undefined) {
    e.preventDefault()
    const i = indexOf(props.modelValue)
    select(list[(i + step + list.length) % list.length].key, { focus: true })
  } else if (e.key === 'Home' || e.key === 'End') {
    e.preventDefault()
    select((e.key === 'Home' ? list[0] : list[list.length - 1]).key, { focus: true })
  }
}

/** Lets the host move focus onto a tab — e.g. when the set has just appeared */
defineExpose({ focusTab: key => select(key, { focus: true }) })

const rootClass = computed(() => ['ds-tabs', props.background ? 'ds-tabs--card' : 'ds-tabs--bare'])
</script>

<template>
  <div :class="rootClass" role="tablist" :aria-label="ariaLabel">
    <button
      v-for="tab in tabs"
      :key="tab.key"
      :id="`${idPrefix}-tab-${tab.key}`"
      ref="tabRefs"
      type="button"
      role="tab"
      class="ds-tab"
      :class="{ 'ds-tab--selected': modelValue === tab.key }"
      :aria-selected="modelValue === tab.key"
      :aria-controls="`${idPrefix}-view-${tab.key}`"
      :tabindex="modelValue === tab.key ? 0 : -1"
      @click="select(tab.key)"
      @keydown="onKeydown"
    >{{ tab.label }}</button>
  </div>
</template>

<style scoped>
/* ── Shared ───────────────────────────────────────────────────────────────
   Both DS types put the label at 16px / line-height normal and distinguish
   the selected tab by weight and colour alone — there is no underline in
   either. The 40px height comes out of 11px of padding above and below a
   ~19px line box, so it is the text that sets it, not a fixed height. */
.ds-tabs {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

.ds-tab {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: 0;
  font-family: var(--font-sans);
  font-size: var(--text-base);          /* 16px */
  font-weight: var(--weight-normal);    /* 400 — DS "Heading 3/Regular" */
  line-height: normal;
  color: var(--color-neutral-500);      /* DS Grayscale/Dark Gray #555555 */
  text-align: center;
  white-space: nowrap;
  word-break: break-word;
  cursor: pointer;
  transition: color var(--transition-default), background var(--transition-default);
}

.ds-tab--selected {
  font-weight: var(--weight-medium);    /* 500 — DS "Heading 3/Medium" */
  color: var(--color-brand-600);        /* DS WebCube/Primary #052474 */
}

/* The DS focus state is a 2px frame in WebCube Primary rather than the
   browser's outline. It is drawn as a pseudo-element because the frame
   bleeds outside the tab's own box by an amount the DS specifies per type. */
.ds-tab:focus-visible { outline: none; }

.ds-tab:focus-visible::after {
  content: '';
  position: absolute;
  border: 2px solid var(--color-brand-600);
  pointer-events: none;
}

/* ── Background = False ───────────────────────────────────────────────────
   Bare labels, 20px apart, no track and no card. The whole control is the
   words, so it leans on whatever it sits on for separation. */
.ds-tabs--bare { gap: 20px; }

.ds-tabs--bare .ds-tab {
  height: 40px;
  padding: 11px 0;
}

.ds-tabs--bare .ds-tab:hover { color: var(--color-brand-600); }

/* 7px of bleed either side, flush top and bottom — DS node 2825:11423 */
.ds-tabs--bare .ds-tab:focus-visible::after {
  inset: 0 -7px;
  border-radius: var(--radius-lg);      /* 8px */
}

/* ── Background = True ────────────────────────────────────────────────────
   The same labels inside a white card. The tint on the selected tab is
   WebCube Primary at 10% over white, and hover is the same at 5% — the DS
   expresses both as a gradient layer, which is a flat fill either way. */
.ds-tabs--card {
  background: var(--color-neutral-0);
  border-radius: var(--radius-lg);      /* 8px */
  /* DS "Common shadows/Lighter Shadow" — three stacked drop shadows */
  box-shadow:
    0 6.65px 5.586px 0 rgba(0, 0, 0, 0.02),
    0 22.336px 18.762px 0 rgba(0, 0, 0, 0.03),
    0 100px 84px 0 rgba(0, 0, 0, 0.05);
}

.ds-tabs--card .ds-tab {
  padding: 10px 16px 11px;
  background: var(--color-neutral-0);
}

.ds-tabs--card .ds-tab:hover {
  background: var(--color-brand-tint-5);
  font-weight: var(--weight-medium);
  color: var(--color-brand-600);
}

.ds-tabs--card .ds-tab--selected,
.ds-tabs--card .ds-tab--selected:hover {
  background: var(--color-brand-tint-10);
}

/* 2px outside the tab on every side, 10px radius — DS node 2831:11858 */
.ds-tabs--card .ds-tab:focus-visible::after {
  inset: -2px;
  border-radius: 10px;
}

/* The DS clips the card so the end tabs' fills follow its corners. Here the
   end tabs carry the radius themselves instead: an `overflow: hidden` card
   would cut the focus frame, which is drawn outside the tab on purpose. */
.ds-tabs--card .ds-tab:first-child { border-radius: var(--radius-lg) 0 0 var(--radius-lg); }
.ds-tabs--card .ds-tab:last-child  { border-radius: 0 var(--radius-lg) var(--radius-lg) 0; }
.ds-tabs--card .ds-tab:focus-visible { z-index: 1; }
</style>
