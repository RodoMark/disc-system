<template>
  <main class="app-container">
    <input type="checkbox" v-model="showFrankenComponent">
    <h1>{{ computedHeaderText }} HEADER</h1>
    <FrankenComponent v-if="showFrankenComponent" />
    <ContentList v-else />
  </main>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

import ContentList from './ContentList.vue'
import FrankenComponent from "./FrankenComponent.vue";

const showFrankenComponent = ref(true);

const computedHeaderText = computed(() => showFrankenComponent.value ? 'FRANKEN' : 'D.I.S.C');
</script>

<style scoped>
.app-container {
  max-width: 720px;
  margin: 0 auto;
  padding: 24px;
}
</style>
