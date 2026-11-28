<template>
  <span
    class="t-tag"
    :class="tagClasses"
    :style="tagStyles"
  >
    <slot />
    <span
      v-if="closable"
      class="t-tag-close"
      @click.stop="handleClose"
    >
      &times;
    </span>
  </span>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  type: {
    type: String,
    default: 'default', // default, primary, success, warning, danger, info
    validator: v => ['default', 'primary', 'success', 'warning', 'danger', 'info'].includes(v)
  },
  size: {
    type: String,
    default: 'medium', // small, medium, large
    validator: v => ['small', 'medium', 'large'].includes(v)
  },
  round: Boolean,
  closable: Boolean,
  color: String,
  textColor: String,
  borderColor: String,
})

const emit = defineEmits(['close'])

const handleClose = (e) => {
  emit('close', e)
}

const tagClasses = computed(() => [
  `t-tag--${props.type}`,
  `t-tag--${props.size}`,
  {
    'is-round': props.round
  }
])

const tagStyles = computed(() => {
  const styles = {}
  if (props.color) styles.backgroundColor = props.color
  if (props.textColor) styles.color = props.textColor
  if (props.borderColor) styles.borderColor = props.borderColor
  return styles
})
</script>

<style scoped>
.t-tag {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  box-sizing: border-box;
  font-weight: 500;
  line-height: 1;
  white-space: nowrap;
  border-radius: 4px;
  border: 1px solid transparent;
  user-select: none;
  transition: all 0.15s ease-in-out;
}

/* Sizes */
.t-tag--small {
  height: 20px;
  padding: 0 6px;
  font-size: 11px;
}

.t-tag--medium {
  height: 26px;
  padding: 0 8px;
  font-size: 12px;
}

.t-tag--large {
  height: 32px;
  padding: 0 12px;
  font-size: 14px;
}

.t-tag.is-round {
  border-radius: 9999px;
}

/* Types */
.t-tag--default {
  background-color: #f2f3f5;
  color: #4e5969;
  border-color: #e5e6eb;
}

.t-tag--primary {
  background-color: #e8f3ff;
  color: #165dff;
  border-color: #bedaff;
}

.t-tag--success {
  background-color: #e8ffea;
  color: #00b42a;
  border-color: #aff0b5;
}

.t-tag--warning {
  background-color: #fff7e8;
  color: #ff7d00;
  border-color: #ffd899;
}

.t-tag--danger {
  background-color: #ffece8;
  color: #f53f3f;
  border-color: #fdbbb0;
}

.t-tag--info {
  background-color: #f2f3f5;
  color: #86909c;
  border-color: #c9cdd4;
}

/* Close icon */
.t-tag-close {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  font-size: 13px;
  line-height: 1;
  margin-left: 2px;
  transition: background-color 0.15s;
}

.t-tag-close:hover {
  background-color: rgba(0, 0, 0, 0.15);
}
</style>
