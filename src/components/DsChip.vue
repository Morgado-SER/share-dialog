<script setup>
/**
 * DsChip — the design system's Chips component.
 *
 * Ported from `Chips` (node 10330:16534), **webCube** variant, size **xs**.
 * That size is a 24px-tall chip: 4px of padding around a 16px line box, with
 * 16px icon slots either side and a 12px label between them.
 *
 * The DS's `Has stroke?` axis is the `stroke` prop. Both are real options:
 * with the stroke the chip has a defined edge of its own, without it the fill
 * carries it. Everything else is identical between the two.
 *
 * The icons are slots, not assets. The DS draws placeholder glyphs in those
 * two slots and marks them swappable (`leftSwapIcon` / `rightSwapIcon`), so
 * each caller passes its own — `IconPlus` to add, `IconClose` to remove.
 *
 * `as` picks the element. A chip that *is* an action ("+ Joanna Lee" adds the
 * person) renders as a button and takes the hover and focus states itself. A
 * chip that merely *carries* one (a name with a × beside it) stays a span, so
 * the only thing in the tab order is the × — which is the real control.
 */
defineProps({
  /** DS `Has stroke?` — true draws the 1px WebCube/30 edge */
  stroke: { type: Boolean, default: true },
  /** The element to render: `button` when the whole chip is the action,
   *  `span` or `li` when it isn't (`li` for a chip inside a list). */
  as:     { type: String, default: 'span', validator: v => ['span', 'button', 'li'].includes(v) },
})
</script>

<template>
  <component
    :is="as"
    :type="as === 'button' ? 'button' : null"
    class="ds-chip"
    :class="{ 'ds-chip--stroke': stroke, 'ds-chip--action': as === 'button' }"
  >
    <span v-if="$slots.left" class="ds-chip__icon"><slot name="left" /></span>
    <span class="ds-chip__label"><slot /></span>
    <span v-if="$slots.right" class="ds-chip__icon"><slot name="right" /></span>
  </component>
</template>

<style scoped>
.ds-chip {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 2px;
  min-width: 24px;
  padding: 4px;
  border: 0;
  border-radius: var(--radius-md);          /* 6px */
  background: var(--color-brand-tint-10);   /* WebCube/10 */
  transition: background var(--transition-default), border-color var(--transition-default);
}

/* Figma draws the stroke *inside* the frame, so both variants of the xs chip
   measure 24px tall and the same width — compare nodes 10330:16550 and
   10339:2046, both 68 × 24. CSS puts the border outside the padding box, so
   the padding gives the border's width back to keep the box at 24px. */
.ds-chip--stroke {
  padding: 3px;
  border: 1px solid var(--color-brand-tint-30);   /* WebCube/30 */
}

/* The label sits in a 16px box of its own, which is what fixes the chip's
   height at 24px whatever the icons do. */
.ds-chip__label {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 16px;
  padding: 0 2px;
  font-size: var(--text-xs);                /* 12px */
  font-weight: var(--weight-normal);
  line-height: normal;
  letter-spacing: 0.24px;
  color: var(--color-brand-600);            /* WebCube/Primary */
  white-space: nowrap;
  word-break: break-word;
}

.ds-chip__icon {
  display: inline-flex;
  flex-shrink: 0;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  color: var(--color-brand-600);
}

.ds-chip__icon :deep(svg) {
  width: 16px;
  height: 16px;
}

/* ── The chip as an action ──
   Only when the whole chip is the control. The DS hover darkens both the fill
   and the stroke by one step (WebCube/10 → /15, /30 → /40). */
.ds-chip--action { cursor: pointer; }

.ds-chip--action:hover,
.ds-chip--action.is-hover {
  background: var(--color-brand-tint-15);
}

.ds-chip--action.ds-chip--stroke:hover,
.ds-chip--action.ds-chip--stroke.is-hover {
  border-color: var(--color-brand-tint-40);
}

/* ── Focus ──
   The DS ring is its own 1px frame in WebCube Primary, sitting 3px outside
   the chip at an 8px radius (node 10330:16613) — not the browser's outline.

   It goes round the *chip*, which is why the second selector is here: when
   the chip isn't itself the control, the control is something inside it (the
   × on a selection chip), and a ring drawn round a 16px icon button reads as
   a circle floating over the neighbouring chip. The DS ring belongs to the
   chip either way, so the chip draws it whichever of the two has focus. */
.ds-chip--action:focus-visible { outline: none; }

.ds-chip--action:focus-visible::after,
.ds-chip:has(:focus-visible)::after {
  content: '';
  position: absolute;
  inset: -3px;
  border: 1px solid var(--color-brand-600);
  border-radius: var(--radius-lg);          /* 8px */
  pointer-events: none;
}
</style>
