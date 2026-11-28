<template>
  <div
    class="t-divider"
    :class="[
      `t-divider--${direction}`,
      hasContent && direction === 'horizontal' ? `t-divider--with-text t-divider--align-${contentPosition}` : '',
      { 'is-dashed': dashed }
    ]"
    :style="dividerStyles"
    role="separator"
  >
    <span v-if="direction === 'horizontal' && hasContent" class="t-divider-text">
      <slot />
    </span>
  </div>
</template>

<script setup>
import { computed, useSlots } from 'vue'

const props = defineProps({
  direction: {
    type: String,
    default: 'horizontal', // horizontal, vertical
    validator: v => ['horizontal', 'vertical'].includes(v)
  },
  contentPosition: {
    type: String,
    default: 'center', // left, center, right
    validator: v => ['left', 'center', 'right'].includes(v)
  },
  dashed: Boolean,
  color: String,
  margin: [String, Number]
})

const slots = useSlots()
const hasContent = computed(() => !!slots.default && slots.default().length > 0)

const dividerStyles = computed(() => {
  const styles = {}
  if (props.color) {
    styles.borderColor = props.color
  }
  if (props.margin !== undefined) {
    const m = typeof props.margin === 'number' ? `${props.margin}px` : props.margin
    if (props.direction === 'horizontal') {
      styles.marginTop = m
      styles.marginBottom = m
    } else {
      styles.marginLeft = m
      styles.marginRight = m
    }
  }
  return styles
})
</script>

<style scoped>
.t-divider {
  border: 0;
  box-sizing: border-box;
}

.t-divider--horizontal {
  display: block;
  height: 1px;
  width: 100%;
  margin: 16px 0;
  border-top: 1px solid #e5e6eb;
}

.t-divider--horizontal.is-dashed {
  border-top-style: dashed;
}

.t-divider--vertical {
  display: inline-block;
  width: 1px;
  height: 1em;
  margin: 0 8px;
  vertical-align: middle;
  position: relative;
  border-left: 1px solid #e5e6eb;
}

.t-divider--vertical.is-dashed {
  border-left-style: dashed;
}

.t-divider--with-text {
  display: flex;
  align-items: center;
  margin: 16px 0;
  border-top: 0;
  white-space: nowrap;
  font-size: 13px;
  color: #86909c;
}

.t-divider--with-text::before,
.t-divider--with-text::after {
  content: '';
  border-top: 1px solid #e5e6eb;
  transform: translateY(50%);
}

.t-divider--with-text.is-dashed::before,
.t-divider--with-text.is-dashed::after {
  border-top-style: dashed;
}

.t-divider--align-center::before,
.t-divider--align-center::after {
  flex: 1;
}

.t-divider--align-left::before {
  width: 5%;
}
.t-divider--align-left::after {
  flex: 1;
}

.t-divider--align-right::before {
  flex: 1;
}
.t-divider--align-right::after {
  width: 5%;
}

.t-divider-text {
  padding: 0 12px;
  font-weight: 500;
}
</style>
