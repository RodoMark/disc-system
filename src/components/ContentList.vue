<template>
  <section class="list-view">
    <ContentListItem
        v-for="item in items"
        :key="item.id"
        :title="item.title"
        :content="item.content"
        :form-issues="item.formIssues"
        :click-button-text="item.clickButtonText"
    />
  </section>
</template>

<script setup lang="ts">
import ContentListItem from './ContentListItem.vue';

type ListItemData = {
  id: string;
  title: string;
  content: string;
  formIssues: string[];
  clickButtonText: string;
}

const items: ListItemData[] = [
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
];
</script>

<style scoped>
.list-view {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
</style>
