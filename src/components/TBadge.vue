<template>
  <div
    class="t-badge-wrapper"
    :class="{ 't-badge-standalone': !hasSlotContent }"
  >
    <slot />
    <sup
      v-if="!hidden && (content !== '' && content !== null && content !== undefined || dot)"
      :class="badgeClasses"
      :style="badgeStyles"
    >
      {{ displayContent }}
    </sup>
  </div>
</template>

<script setup>
import { computed, useSlots } from 'vue'

const props = defineProps({
  value: [String, Number],
  max: {
    type: Number,
    default: 99
  },
  dot: Boolean,
  hidden: Boolean,
  type: {
    type: String,
    default: 'danger', // danger, primary, success, warning, info
    validator: v => ['danger', 'primary', 'success', 'warning', 'info', 'default'].includes(v)
  },
  color: String,
  textColor: String
})

const slots = useSlots()
const hasSlotContent = computed(() => !!slots.default && slots.default().length > 0)

const content = computed(() => props.value)

const displayContent = computed(() => {
  if (props.dot) return ''
  if (typeof props.value === 'number' && props.max && props.value > props.max) {
    return `${props.max}+`
  }
  return props.value ?? ''
})

const badgeClasses = computed(() => [
  't-badge-content',
  `t-badge--${props.type}`,
  {
    'is-dot': props.dot,
    'is-fixed': hasSlotContent.value
  }
])

const badgeStyles = computed(() => {
  const styles = {}
  if (props.color) styles.backgroundColor = props.color
  if (props.textColor) styles.color = props.textColor
  return styles
})
</script>

<style scoped>
.t-badge-wrapper {
  position: relative;
  display: inline-flex;
  vertical-align: middle;
  flex-shrink: 0;
}

.t-badge-content {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  height: 18px;
  min-width: 18px;
  padding: 0 5px;
  font-size: 11px;
  font-weight: 600;
  line-height: 1;
  border-radius: 9px;
  color: #fff;
  white-space: nowrap;
  box-sizing: border-box;
  z-index: 10;
  border: 1px solid #fff;
}

.t-badge-content.is-fixed {
  position: absolute;
  top: 0;
  right: 0;
  transform: translateY(-50%) translateX(50%);
}

.t-badge-content.is-dot {
  height: 8px;
  width: 8px;
  min-width: 8px;
  padding: 0;
  border-radius: 50%;
}

.t-badge-content.is-dot.is-fixed {
  transform: translateY(-50%) translateX(50%);
}

.t-badge--danger {
  background-color: #f53f3f;
}

.t-badge--primary {
  background-color: #165dff;
}

.t-badge--success {
  background-color: #00b42a;
}

.t-badge--warning {
  background-color: #ff7d00;
}

.t-badge--info {
  background-color: #86909c;
}

.t-badge--default {
  background-color: #e5e6eb;
  color: #4e5969;
  border-color: #c9cdd4;
}
</style>
