<template>
  <div class="main-container">
    <h1>Content Manager</h1>

    <div
        v-for="(item, index) in items"
        :key="item.id"
        :ref="(el) => setListItemRef(el, item.id)"
        class="list-item"
    >
      <div class="list-item__header">
        <h2>{{ item.title }}</h2>
        <span v-if="item.formIssues.length" class="issue-count">
          {{ item.formIssues.length }} issues
        </span>
      </div>

      <div class="list-item__content">
        {{ item.content }}
      </div>

      <div class="list-item__actions">
        <button @click="handleOpenDialog(item.id, index)">
          {{ item.clickButtonText }}
        </button>
      </div>
    </div>

    <div v-if="isDialogOpen" class="dialog-overlay">
      <div class="dialog">
        <h2>{{ currentListItem?.title }}</h2>

        <p>{{ currentListItem?.content }}</p>

        <div v-if="currentListItem?.formIssues?.length" class="dialog-issues">
          <h3>Form Issues</h3>
          <ul>
            <li
                v-for="(issue, issueIndex) in currentListItem.formIssues"
                :key="`${currentListItem.id}-${issueIndex}`"
            >
              {{ issue }}
            </li>
          </ul>
        </div>

        <div class="dialog-actions">
          <button @click="handlePrimaryAction">
            {{ currentListItem?.clickButtonText }}
          </button>
          <button @click="closeDialog">
            Close
          </button>
        </div>
      </div>
    </div>

    <pre class="debug-panel">
selectedRefId: {{ selectedRefId }}
currentListItem: {{ currentListItem }}
dialogOpenedFromIndex: {{ dialogOpenedFromIndex }}
itemCountWithIssues: {{ itemCountWithIssues }}
hasUnsavedChanges: {{ hasUnsavedChanges }}
    </pre>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, ref } from 'vue';

interface ListItemData {
  id: string;
  title: string;
  content: string;
  formIssues: string[];
  clickButtonText: string;
}

interface CurrentListItemDetails extends ListItemData {
  ref: HTMLDivElement | null;
  openedAt: string;
  hasIssues: boolean;
}

const items = ref<ListItemData[]>([
  {
    id: 'item-1',
    title: 'Profile Settings',
    content: 'Update your profile information and review any outstanding issues.',
    formIssues: ['Missing last name', 'Phone number is invalid'],
    clickButtonText: 'Fix Profile',
  },
  {
    id: 'item-2',
    title: 'Billing Details',
    content: 'Review billing settings before continuing to the next step.',
    formIssues: [],
    clickButtonText: 'Review Billing',
  },
  {
    id: 'item-3',
    title: 'Security Settings',
    content: 'Enable additional account protections and resolve warnings.',
    formIssues: ['2FA is not enabled', 'Backup email missing'],
    clickButtonText: 'Update Security',
  },
]);

const listItemRefs = ref<Record<string, HTMLDivElement | null>>({});
const currentListItem = ref<CurrentListItemDetails | null>(null);
const selectedRefId = ref<string | null>(null);
const dialogOpenedFromIndex = ref<number | null>(null);
const isDialogOpen = ref(false);
const hasUnsavedChanges = ref(false);

const itemCountWithIssues = computed((): number => {
  return items.value.filter((item) => item.formIssues.length > 0).length;
});

function setListItemRef(el: Element | null, id: string): void {
  listItemRefs.value[id] = el instanceof HTMLDivElement ? el : null;
}

function handleOpenDialog(id: string, index: number): void {
  const matchingItem = items.value.find((item) => item.id === id);
  const matchingRef = listItemRefs.value[id] ?? null;

  if (!matchingItem) {
    return;
  }

  selectedRefId.value = id;
  dialogOpenedFromIndex.value = index;

  currentListItem.value = {
    id: matchingItem.id,
    title: matchingItem.title,
    content: matchingItem.content,
    formIssues: matchingItem.formIssues,
    clickButtonText: matchingItem.clickButtonText,
    ref: matchingRef,
    openedAt: new Date().toISOString(),
    hasIssues: matchingItem.formIssues.length > 0,
  };

  isDialogOpen.value = true;
  hasUnsavedChanges.value = false;

  nextTick(() => {
    if (matchingRef) {
      matchingRef.scrollIntoView({
        behavior: 'smooth',
        block: 'center',
      });

      matchingRef.classList.add('list-item--active');

      window.setTimeout(() => {
        matchingRef.classList.remove('list-item--active');
      }, 1200);
    }
  });
}

function handlePrimaryAction(): void {
  if (!currentListItem.value) {
    return;
  }

  hasUnsavedChanges.value = true;

  console.log('Submitting dialog for:', currentListItem.value.title);

  closeDialog();
}

function closeDialog(): void {
  isDialogOpen.value = false;
}

function resetAllItems(): void {
  currentListItem.value = null;
  selectedRefId.value = null;
  dialogOpenedFromIndex.value = null;
  isDialogOpen.value = false;
  hasUnsavedChanges.value = false;
}
</script>

<style scoped>
.main-container {
  max-width: 720px;
  margin: 0 auto;
  padding: 24px;
}

.list-item {
  border: 1px solid #d1d5db;
  padding: 16px;
  margin-bottom: 12px;
  border-radius: 8px;
}

.list-item--active {
  outline: 2px solid #2563eb;
}

.list-item__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.issue-count {
  font-size: 12px;
  font-weight: 600;
  color: #b91c1c;
}

.list-item__content {
  margin: 12px 0;
}

.list-item__actions {
  display: flex;
  gap: 8px;
}

.dialog-overlay {
  position: fixed;
  inset: 0;
  background: rgb(0 0 0 / 35%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.dialog {
  width: 100%;
  max-width: 520px;
  background: white;
  border-radius: 10px;
  padding: 24px;
}

.dialog-issues {
  margin-top: 16px;
}

.dialog-actions {
  display: flex;
  gap: 8px;
  margin-top: 20px;
}

.debug-panel {
  margin-top: 24px;
  padding: 16px;
  background: #f3f4f6;
  font-size: 12px;
  overflow: auto;
}
</style>
