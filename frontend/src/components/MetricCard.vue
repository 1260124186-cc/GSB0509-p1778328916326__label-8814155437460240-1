<template>
  <a-card :bordered="false" class="metric-card glass">
    <div class="metric-top">
      <div class="metric-icon" :style="{ backgroundColor: iconBg }">
        <component :is="icon" :style="{ color: iconColor }" />
      </div>
      <slot name="tag">
        <a-tag v-if="tag" size="small" :color="tagColor">{{ tag }}</a-tag>
      </slot>
    </div>
    <div class="metric-body">
      <slot name="label">
        <span class="metric-label">{{ label }}</span>
      </slot>
      <div class="metric-value">
        <a-statistic
          :value="value"
          :precision="precision"
          :animation="animation"
          :group-separator="groupSeparator"
        />
        <span v-if="suffix" class="metric-suffix">{{ suffix }}</span>
      </div>
    </div>
  </a-card>
</template>

<script setup lang="ts">
import { type Component } from 'vue'

interface Props {
  icon: Component
  iconColor: string
  iconBg: string
  label: string
  value: number
  precision?: number
  suffix?: string
  tag?: string
  tagColor?: string
  animation?: boolean
  groupSeparator?: string
}

withDefaults(defineProps<Props>(), {
  precision: 0,
  animation: true,
  groupSeparator: ','
})
</script>

<style scoped>
.metric-card {
  padding: 20px;
  border-radius: 20px;
}

.metric-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.metric-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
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
  font-size: 28px;
  font-weight: 700;
  color: var(--text-strong);
}

.metric-suffix {
  color: var(--text-muted);
  font-weight: 600;
}
</style>
