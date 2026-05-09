<script setup lang="ts">
import type { Component } from 'vue'

defineProps<{
  icon: Component
  iconColor: string
  iconBg: string
}>()
</script>

<template>
  <div class="icon-tag-header">
    <div class="header-icon" :style="{ backgroundColor: iconBg }">
      <component :is="icon" :style="{ color: iconColor }" />
    </div>
    <slot name="tag" />
  </div>
</template>

<style scoped>
.icon-tag-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.header-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
