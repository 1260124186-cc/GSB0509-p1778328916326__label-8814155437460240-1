<script setup lang="ts">
import type { Component } from 'vue'
import IconTagHeader from './IconTagHeader.vue'

defineProps<{
  title: string
  value: number
  precision?: number
  suffix?: string
  icon: Component
  iconColor: string
  iconBg: string
  tagText?: string
  tagColor?: string
}>()
</script>

<template>
  <a-card :bordered="false" class="metric-card glass">
    <IconTagHeader :icon="icon" :icon-color="iconColor" :icon-bg="iconBg">
      <template #tag>
        <slot name="tag">
          <a-tag v-if="tagText" size="small" :color="tagColor">{{ tagText }}</a-tag>
        </slot>
      </template>
    </IconTagHeader>
    <div class="metric-body">
      <span class="metric-label">{{ title }}</span>
      <div class="metric-value">
        <a-statistic :value="value" :precision="precision" animation />
        <span v-if="suffix" class="metric-suffix">{{ suffix }}</span>
      </div>
    </div>
  </a-card>
</template>

<style scoped>
.metric-card {
  border-radius: 20px;
  padding: 6px;
}

.metric-label {
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.4px;
  color: var(--text-muted);
  font-weight: 600;
}

.metric-value {
  display: flex;
  align-items: baseline;
  gap: 6px;
}

:deep(.arco-statistic-value) {
  font-size: 30px;
  font-weight: 700;
  color: var(--text-strong);
}

.metric-suffix {
  color: var(--text-muted);
  font-weight: 600;
}
</style>
