<template>
  <div
    v-if="visible"
    class="t-alert"
    :class="alertClasses"
  >
    <div v-if="showIcon" class="t-alert-icon">
      <slot name="icon">
        <span v-if="type === 'info'">ℹ️</span>
        <span v-else-if="type === 'success'">✓</span>
        <span v-else-if="type === 'warning'">⚠️</span>
        <span v-else-if="type === 'danger'">✕</span>
      </slot>
    </div>

    <div class="t-alert-content">
      <div v-if="title || $slots.title" class="t-alert-title">
        <slot name="title">{{ title }}</slot>
      </div>
      <div v-if="description || $slots.default" class="t-alert-description">
        <slot>{{ description }}</slot>
      </div>
    </div>

    <div v-if="closable" class="t-alert-close" @click="handleClose">
      <slot name="close">&times;</slot>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  title: String,
  description: String,
  type: {
    type: String,
    default: 'info', // info, success, warning, danger
    validator: v => ['info', 'success', 'warning', 'danger'].includes(v)
  },
  showIcon: {
    type: Boolean,
    default: true
  },
  closable: Boolean,
  bordered: {
    type: Boolean,
    default: true
  }
})

const emit = defineEmits(['close'])
const visible = ref(true)

const handleClose = (e) => {
  visible.value = false
  emit('close', e)
}

const alertClasses = computed(() => [
  `t-alert--${props.type}`,
  {
    'is-bordered': props.bordered
  }
])
</script>

<style scoped>
.t-alert {
  display: flex;
  align-items: flex-start;
  padding: 10px 14px;
  border-radius: 6px;
  box-sizing: border-box;
  font-size: 14px;
  line-height: 1.5;
  transition: opacity 0.2s;
  gap: 10px;
}

.t-alert-icon {
  font-size: 16px;
  line-height: 1.3;
  flex-shrink: 0;
}

.t-alert-content {
  flex: 1;
  min-width: 0;
}

.t-alert-title {
  font-weight: 600;
  margin-bottom: 2px;
}

.t-alert-description {
  font-size: 13px;
  color: inherit;
  opacity: 0.9;
}

.t-alert-close {
  cursor: pointer;
  font-size: 18px;
  line-height: 1;
  color: inherit;
  opacity: 0.6;
  flex-shrink: 0;
  transition: opacity 0.15s;
}

.t-alert-close:hover {
  opacity: 1;
}

/* Types */
.t-alert--info {
  background-color: #f2f3f5;
  color: #1d2129;
}
.t-alert--info.is-bordered {
  border: 1px solid #e5e6eb;
}

.t-alert--success {
  background-color: #e8ffea;
  color: #00871f;
}
.t-alert--success.is-bordered {
  border: 1px solid #aff0b5;
}

.t-alert--warning {
  background-color: #fff7e8;
  color: #d25f00;
}
.t-alert--warning.is-bordered {
  border: 1px solid #ffd899;
}

.t-alert--danger {
  background-color: #ffece8;
  color: #cb2626;
}
.t-alert--danger.is-bordered {
  border: 1px solid #fdbbb0;
}
</style>
