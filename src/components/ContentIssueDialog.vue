<template>
  <div
      v-if="isOpen"
      class="dialog-overlay"
  >
    <div class="dialog">
      <h2>{{ title }}</h2>

      <p>{{ content }}</p>

      <div
          v-if="formIssues.length"
          class="dialog-issues"
      >
        <h3>Form Issues</h3>
        <ul>
          <li
              v-for="(issue, index) in formIssues"
              :key="`${title}-${index}`"
          >
            {{ issue }}
          </li>
        </ul>
      </div>

      <div class="dialog-actions">
        <button>
          {{ clickButtonText }}
        </button>

        <button @click="$emit('close')">
          Close
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  isOpen: boolean;
  title: string;
  content: string;
  formIssues: string[];
  clickButtonText: string;
}>();

defineEmits<{
  (e: 'close'): void;
}>();
</script>

<style scoped>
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
</style>
