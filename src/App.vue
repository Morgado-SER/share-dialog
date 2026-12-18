<template>
  <div class="prototype-shell" :class="{ 'prototype-shell--stage': isDialogView }">
    <header class="prototype-header">
      <span class="prototype-badge">Prototype</span>
      <!-- Top-level page heading, so the document doesn't start at <h2> (a11y #18) -->
      <h1 class="prototype-title">Share Dialog</h1>
    </header>

    <!-- Nav tabs -->
    <nav class="prototype-nav">
      <button
        class="prototype-nav__tab"
        :class="{ 'prototype-nav__tab--active': view === 'share' }"
        @click="view = 'share'"
      >Share</button>
      <button
        class="prototype-nav__tab"
        :class="{ 'prototype-nav__tab--active': view === 'rights' }"
        @click="view = 'rights'"
      >Rights</button>
      <button
        class="prototype-nav__tab"
        :class="{ 'prototype-nav__tab--active': view === 'components' }"
        @click="view = 'components'"
      >Components</button>
      <button
        class="prototype-nav__tab"
        :class="{ 'prototype-nav__tab--active': view === 'a11y' }"
        @click="view = 'a11y'"
      >Accessibility</button>

      <!-- Prototype chrome, not part of the dialog: switches between the
           "select all" studies in the permissions table. Lives in the nav
           so it never sits on top of the dialog. -->
      <div v-if="view === 'rights'" class="study-switch" role="radiogroup" aria-label="Select-all study">
        <span class="study-switch__label">Select-all test</span>
        <button
          v-for="s in BULK_STUDIES"
          :key="s.key"
          type="button"
          role="radio"
          class="study-switch__option"
          :class="{ 'study-switch__option--active': bulkVariant === s.key }"
          :aria-checked="bulkVariant === s.key"
          @click="bulkVariant = s.key"
        >{{ s.label }}</button>
      </div>
    </nav>

    <!-- Share dialog (simple) -->
    <main v-if="view === 'share'" class="prototype-stage">
      <ShareDialog
        v-if="shareOpen"
        item-name="Project Alpha — Q3 Report"
        @close="closeShare"
        @cancel="closeShare"
        @done="closeShare"
        @add="handleAdd"
      />
      <!-- Trigger so the dialog has a real open/close lifecycle: focus moves in
           on open and returns here on close (a11y #2) -->
      <button
        v-else
        ref="shareTriggerRef"
        type="button"
        class="prototype-trigger"
        @click="openShare"
      >Open Share dialog</button>
    </main>

    <!-- Rights dialog (advanced) -->
    <main v-else-if="view === 'rights'" class="prototype-stage">
      <RightsDialog
        v-if="rightsOpen"
        :bulk-variant="bulkVariant"
        item-name="Project Alpha — Q3 Report"
        @close="closeRights"
        @cancel="closeRights"
        @done="closeRights"
        @add="handleAdd"
      />
      <button
        v-else
        ref="rightsTriggerRef"
        type="button"
        class="prototype-trigger"
        @click="rightsOpen = true"
      >Open Rights dialog</button>
    </main>

    <!-- Accessibility report / checklist -->
    <main v-else-if="view === 'a11y'" class="prototype-gallery">
      <AccessibilityReport />
    </main>

    <!-- Component gallery -->
    <main v-else class="prototype-gallery">

      <!-- Avatar variants -->
      <section class="gallery-section">
        <h3 class="gallery-section__title">Avatar — all variants</h3>
        <div class="gallery-row">
          <div class="gallery-item">
            <AvatarItem type="Avatar" src="https://i.pravatar.cc/84?img=12" name="João Morgado" />
            <span class="gallery-label">Avatar</span>
          </div>
          <div class="gallery-item">
            <AvatarItem type="User" />
            <span class="gallery-label">User</span>
          </div>
          <div class="gallery-item">
            <AvatarItem type="Group" />
            <span class="gallery-label">Group</span>
          </div>
          <div class="gallery-item">
            <AvatarItem type="Unit" />
            <span class="gallery-label">Unit</span>
          </div>
          <div class="gallery-item">
            <AvatarItem type="Role" />
            <span class="gallery-label">Role</span>
          </div>
        </div>
      </section>

      <!-- ShareItem — Tertiary variants -->
      <section class="gallery-section">
        <h3 class="gallery-section__title">ShareItem — Tertiary (search result / person)</h3>
        <div class="gallery-col">
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Default</span>
            <ShareItem type="Tertiary" state="Default" name="João Morgado" sub-text="joao.morgado@doxis.com" />
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Hover</span>
            <ShareItem type="Tertiary" state="Hover" name="João Morgado" sub-text="joao.morgado@doxis.com" />
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Selected</span>
            <ShareItem type="Tertiary" state="Selected" name="João Morgado" sub-text="joao.morgado@doxis.com" />
          </div>
        </div>
      </section>

      <!-- ShareItem — Secondary variants -->
      <section class="gallery-section">
        <h3 class="gallery-section__title">ShareItem — Secondary (search result / role)</h3>
        <div class="gallery-col">
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Default</span>
            <ShareItem type="Secondary" state="Default" name="João Morgado" sub-text="Administrator" tag="Role" />
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Hover</span>
            <ShareItem type="Secondary" state="Hover" name="João Morgado" sub-text="Administrator" tag="Role" />
          </div>
        </div>
      </section>

      <!-- Chips — the design system's component -->
      <section class="gallery-section">
        <h3 class="gallery-section__title">Chips — design system (webCube, xs)</h3>
        <p class="gallery-note">
          Ported from <code>Chips</code>, webCube variant, size xs. 24px tall whether or not
          it has the stroke. The icon slots are swappable: <code>+</code> to add,
          <code>×</code> to remove, or neither.
        </p>
        <div class="gallery-col">
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Stroke</span>
            <DsChip><template #left><IconPlus /></template>Tag</DsChip>
            <DsChip>Tag<template #right><IconClose class="gallery-chip-icon" /></template></DsChip>
            <DsChip>Tag</DsChip>
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">No stroke</span>
            <DsChip :stroke="false"><template #left><IconPlus /></template>Tag</DsChip>
            <DsChip :stroke="false">Tag<template #right><IconClose class="gallery-chip-icon" /></template></DsChip>
            <DsChip :stroke="false">Tag</DsChip>
          </div>
        </div>
      </section>

      <!-- Suggestion chip — deliberately not the DS chip -->
      <section class="gallery-section">
        <h3 class="gallery-section__title">Suggestion chip</h3>
        <p class="gallery-note">
          The original flat gray chip, kept on purpose: the whole chip adds the person.
        </p>
        <div class="gallery-col">
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Default</span>
            <SuggestionChip label="Tatiana" />
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Hover</span>
            <SuggestionChip label="Ingo Gerken" hover />
          </div>
        </div>
      </section>

      <!-- Link button — Permissions view states -->
      <section class="gallery-section">
        <h3 class="gallery-section__title">Link button — Permissions view</h3>
        <div class="gallery-col">
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Default</span>
            <button type="button" class="link-btn">Show permissions view</button>
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Hover</span>
            <button type="button" class="link-btn link-btn--hover">Show permissions view</button>
          </div>
          <div class="gallery-item gallery-item--row">
            <span class="gallery-label gallery-label--inline">Disabled</span>
            <button type="button" class="link-btn link-btn--disabled">Show permissions view</button>
          </div>
        </div>
      </section>

    </main>

    <!-- Source reference — which files build the current screen -->
    <footer class="prototype-source">
      <span class="prototype-source__label">Source on GitHub:</span>
      <a
        v-for="file in currentSource"
        :key="file"
        class="prototype-source__link"
        :href="`${REPO_BLOB}/${file}`"
        target="_blank"
        rel="noopener noreferrer"
      >{{ file.split('/').pop() }}</a>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, nextTick } from 'vue'
import ShareDialog  from './components/ShareDialog.vue'
import RightsDialog from './components/RightsDialog.vue'
import AvatarItem   from './components/AvatarItem.vue'
import ShareItem    from './components/ShareItem.vue'
import SuggestionChip from './components/SuggestionChip.vue'
import DsChip       from './components/DsChip.vue'
import IconPlus     from './components/icons/IconPlus.vue'
import IconClose    from './components/icons/IconClose.vue'
import AccessibilityReport from './components/AccessibilityReport.vue'

const view = ref('rights')

/* The "select all" studies for the permissions table — see PermissionsPanel */
const BULK_STUDIES = [
  { key: 'menu',   label: 'A · Menu' },
  { key: 'column', label: 'B · Column header' },
  { key: 'preset', label: 'C · Presets' },
]
const bulkVariant = ref('menu')

// Direct links to the source files behind each screen, for developers
const REPO_BLOB = 'https://github.com/Morgado-SER/share-dialog/blob/main'

const SOURCE_FILES = {
  share: [
    'src/components/ShareDialog.vue',
    'src/components/ShareItem.vue',
    'src/components/AvatarItem.vue',
    'src/components/SuggestionChip.vue',
    'src/data/mockSearchData.js',
  ],
  rights: [
    'src/components/RightsDialog.vue',
    'src/components/PermissionsPanel.vue',
    'src/components/ShareItem.vue',
    'src/components/AvatarItem.vue',
    'src/components/SuggestionChip.vue',
    'src/data/mockPermissions.js',
  ],
  components: [
    'src/App.vue',
    'src/components/DsChip.vue',
    'src/components/AvatarItem.vue',
    'src/components/ShareItem.vue',
    'src/components/SuggestionChip.vue',
  ],
  a11y: [
    'Accessibility.md',
    'src/components/AccessibilityReport.vue',
    'src/data/accessibilityFindings.js',
  ],
}

const currentSource = computed(() => SOURCE_FILES[view.value])

/* Dialog views pin the shell to the viewport height so the stage below has a
   definite height — that is what lets a dialog cap itself at `max-height: 100%`.
   The gallery views keep ordinary page scrolling. */
const isDialogView = computed(() => ['share', 'rights'].includes(view.value))

// Share dialog open/close — the dialog traps focus, so it needs a real way out
// and somewhere to return focus to (a11y #1, #2)
const shareOpen       = ref(true)
const shareTriggerRef = ref(null)

function openShare() {
  shareOpen.value = true
}

function closeShare() {
  shareOpen.value = false
  nextTick(() => shareTriggerRef.value?.focus())
}

const rightsOpen       = ref(true)
const rightsTriggerRef = ref(null)


function closeRightsDs() {
  rightsDsOpen.value = false
  nextTick(() => rightsDsTriggerRef.value?.focus())
}

function closeRights() {
  rightsOpen.value = false
  nextTick(() => rightsTriggerRef.value?.focus())
}

function handleCancel()     { console.log('Cancelled') }
function handleDone()       { console.log('Done') }
function handleAdd(result)  { console.log('Added:', result.name) }
</script>

<style scoped>
.prototype-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* On the dialog views only, pin the shell to the viewport. .prototype-stage
   then has a *definite* height, which is what lets a dialog cap itself with
   `max-height: 100%` instead of spilling off the screen. The gallery views
   are left alone so they keep scrolling the page as before. */
.prototype-shell--stage {
  height: 100vh;
  height: 100dvh;
  min-height: 0;
  overflow: hidden;
}

/* ── Header ── */
.prototype-header {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-6);
  background: var(--color-neutral-800);
  border-bottom: 1px solid var(--color-neutral-700);
  flex-shrink: 0;
}

.prototype-badge {
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-brand-300);
  background: rgba(5, 36, 116, 0.4);
  padding: var(--space-1) var(--space-2);
  border-radius: var(--radius-full);
}

.prototype-title {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  color: var(--color-neutral-300);
}

/* ── Nav tabs ── */
.prototype-nav {
  display: flex;
  gap: var(--space-1);
  padding: 0 var(--space-6);
  background: var(--color-neutral-800);
  border-bottom: 1px solid var(--color-neutral-700);
  flex-shrink: 0;
}

.prototype-nav__tab {
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  color: var(--color-neutral-400);
  padding: var(--space-2) var(--space-3);
  border-bottom: 2px solid transparent;
  transition: color var(--transition-default), border-color var(--transition-default);
}

.prototype-nav__tab:hover {
  color: var(--color-neutral-200);
}

.prototype-nav__tab--active {
  color: var(--color-neutral-0);
  border-bottom-color: var(--color-brand-400);
}

/* ── Dialog stage ── */
.study-switch {
  align-self: center;
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 2px;
  padding: 3px;
  border-radius: 999px;
  background: #111111;
  font-size: 12px;
  white-space: nowrap;
}
.study-switch__label { padding: 0 8px 0 10px; color: #9a9a9a; }
.study-switch__option {
  height: 26px;
  padding: 0 12px;
  border-radius: 999px;
  background: transparent;
  color: #d6d6d6;
  cursor: pointer;
}
.study-switch__option:hover { background: #2e2e2e; }
.study-switch__option--active { background: #ffffff; color: #111111; font-weight: 500; }
.study-switch__option:focus-visible { outline: 2px solid #8fa6ff; outline-offset: 1px; }

.prototype-stage {
  flex: 1;
  min-height: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: var(--space-8);
  background: var(--color-bg-page);
  overflow: auto;
}

/* ── Dialog trigger (shown while the dialog is closed) ── */
.prototype-trigger {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  padding: 0 16px;
  border-radius: var(--radius-lg);
  background: var(--color-brand-600);
  color: var(--color-neutral-0);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  line-height: 1;
  cursor: pointer;
  transition: background var(--transition-default);
}

.prototype-trigger:hover {
  background: var(--color-brand-700);
}

/* ── Component gallery ── */
.prototype-gallery {
  flex: 1;
  padding: var(--space-8) var(--space-10);
  background: #ffffff;
  display: flex;
  flex-direction: column;
  gap: var(--space-10);
}

.gallery-section {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.gallery-section__title {
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-neutral-400);
}

.gallery-note {
  margin: calc(var(--space-2) * -1) 0 0;
  max-width: 62ch;
  font-size: var(--text-sm);
  line-height: 1.5;
  color: var(--color-neutral-400);
}

.gallery-chip-icon {
  width: 12px;
  height: 12px;
}

.gallery-note code {
  font-family: var(--font-mono);
  font-size: 0.92em;
  color: var(--color-neutral-500);
}

.gallery-row {
  display: flex;
  align-items: flex-end;
  gap: var(--space-6);
  flex-wrap: wrap;
}

.gallery-col {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  max-width: 512px;
}

.gallery-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-2);
}

.gallery-item--row {
  flex-direction: row;
  align-items: center;
  gap: var(--space-4);
}

.gallery-label {
  font-size: var(--text-xs);
  color: var(--color-neutral-400);
}

.gallery-label--inline {
  width: 56px;
  text-align: right;
  flex-shrink: 0;
}

/* ── Link button demo (Permissions view states) ── */
.link-btn {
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

.link-btn:hover,
.link-btn--hover {
  text-decoration-color: currentColor;
}

.link-btn--disabled,
.link-btn--disabled:hover {
  color: #c3c3c3;
  text-decoration-color: transparent;
  cursor: not-allowed;
}

/* ── Source reference bar ── */
.prototype-source {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-6);
  background: var(--color-neutral-800);
  border-top: 1px solid var(--color-neutral-700);
  flex-shrink: 0;
}

.prototype-source__label {
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--color-neutral-400);
}

.prototype-source__link {
  font-size: var(--text-xs);
  font-family: var(--font-mono, ui-monospace, monospace);
  color: var(--color-brand-300);
  padding: 2px 6px;
  border-radius: var(--radius-sm);
  background: rgba(5, 36, 116, 0.4);
  text-decoration: none;
  transition: color var(--transition-default), background var(--transition-default);
}

.prototype-source__link:hover {
  color: var(--color-neutral-0);
  background: var(--color-brand-600);
}

/* ── Responsive chrome ───────────────────────────────────────────────
   Below 640px the prototype frame gets out of the dialog's way: less
   padding around the stage, and the tab bar scrolls sideways rather
   than wrapping (wrapping would eat into the dialog's height). */
@media (max-width: 640px) {
  .prototype-header,
  .prototype-source {
    padding-left: var(--space-4);
    padding-right: var(--space-4);
  }

  .prototype-nav {
    padding: 0 var(--space-2);
    overflow-x: auto;
    flex-wrap: nowrap;
  }

  .prototype-nav__tab {
    white-space: nowrap;
  }

  /* Keep the source bar to one line too — wrapped, it eats height the
     dialog needs. */
  .prototype-source {
    flex-wrap: nowrap;
    overflow-x: auto;
  }

  .prototype-source__label,
  .prototype-source__link {
    white-space: nowrap;
  }

  .prototype-stage {
    padding: var(--space-4);
  }

  .prototype-gallery {
    padding: var(--space-6) var(--space-4);
  }
}
</style>
