<template>
  <div class="icon-tag-header">
    <div class="icon-wrapper" :style="{ backgroundColor: iconBg }">
      <component :is="icon" :style="{ color: iconColor }" />
    </div>
    <slot name="right">
      <a-tag v-if="tag" size="small" :color="tagColor">{{ tag }}</a-tag>
    </slot>
  </div>
</template>

<script setup lang="ts">
import type { Component } from 'vue'

interface Props {
  icon: Component
  iconColor: string
  iconBg: string
  tag?: string
  tagColor?: string
}

withDefaults(defineProps<Props>(), {
  tagColor: 'green'
})
</script>

<style scoped>
.icon-tag-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.icon-wrapper {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
