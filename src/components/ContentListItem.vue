<template>
  <article class="list-item">
    <div class="list-item__header">
      <h2>{{ title }}</h2>

      <span
          v-if="formIssues.length"
          class="issue-count"
      >
        {{ formIssues.length }} issues
      </span>
    </div>

    <div class="list-item__content">
      {{ content }}
    </div>

    <div class="list-item__actions">
      <button @click="openDialog">
        {{ clickButtonText }}
      </button>
    </div>

    <ContentIssueDialog
        :is-open="isDialogOpen"
        :title="title"
        :content="content"
        :form-issues="formIssues"
        :click-button-text="clickButtonText"
        @close="closeDialog"
    />
  </article>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import ContentIssueDialog from './ContentIssueDialog.vue';

defineProps<{
  title: string;
  content: string;
  formIssues: string[];
  clickButtonText: string;
}>();

const isDialogOpen = ref(false);

function openDialog(): void {
  isDialogOpen.value = true;
}

function closeDialog(): void {
  isDialogOpen.value = false;
}
</script>

<style scoped>
.list-item {
  border: 1px solid #d1d5db;
  padding: 16px;
  border-radius: 8px;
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
  justify-content: flex-end;
}
</style>
