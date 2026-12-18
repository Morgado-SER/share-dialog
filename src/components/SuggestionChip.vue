<template>
  <!-- The whole chip is the action — clicking it adds the person — so it is
       the DS chip in its button form, with the add glyph in the left slot. -->
  <DsChip
    as="button"
    class="suggestion-chip"
    :class="{ 'is-hover': hover }"
    @click="emit('select')"
  >
    <template #left><IconPlus /></template>
    {{ label }}
  </DsChip>
</template>

<script setup>
import DsChip from './DsChip.vue'
import IconPlus from './icons/IconPlus.vue'

defineProps({
  label: { type: String, required: true },
  /** Force the hover appearance — used by the component gallery */
  hover: { type: Boolean, default: false },
})

const emit = defineEmits(['select'])
</script>
