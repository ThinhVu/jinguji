<template>
  <div
    class="t-avatar"
    :class="avatarClasses"
    :style="avatarStyles"
    @click="$emit('click', $event)"
  >
    <img
      v-if="src && !hasLoadError"
      :src="src"
      :alt="alt"
      class="t-avatar-img"
      @error="handleImgError"
    />
    <span v-else-if="text" class="t-avatar-text">{{ text }}</span>
    <span v-else class="t-avatar-icon">
      <slot>👤</slot>
    </span>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  src: String,
  alt: {
    type: String,
    default: 'avatar'
  },
  text: String,
  size: {
    type: [Number, String],
    default: 'medium' // small, medium, large or numeric px e.g. 48
  },
  shape: {
    type: String,
    default: 'circle', // circle, square
    validator: v => ['circle', 'square'].includes(v)
  },
  color: String,
  backgroundColor: String
})

defineEmits(['click'])

const hasLoadError = ref(false)

const handleImgError = () => {
  hasLoadError.value = true
}

const avatarClasses = computed(() => {
  const isNamedSize = typeof props.size === 'string' && ['small', 'medium', 'large'].includes(props.size)
  return [
    `t-avatar--${props.shape}`,
    isNamedSize ? `t-avatar--${props.size}` : ''
  ]
})

const avatarStyles = computed(() => {
  const styles = {}
  if (typeof props.size === 'number' || (typeof props.size === 'string' && !['small', 'medium', 'large'].includes(props.size))) {
    const s = typeof props.size === 'number' ? `${props.size}px` : props.size
    styles.width = s
    styles.height = s
    styles.fontSize = `calc(${s} / 2.5)`
  }
  if (props.backgroundColor) styles.backgroundColor = props.backgroundColor
  if (props.color) styles.color = props.color
  return styles
})
</script>

<style scoped>
.t-avatar {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background-color: #c9cdd4;
  color: #fff;
  font-weight: 500;
  overflow: hidden;
  user-select: none;
  box-sizing: border-box;
  vertical-align: middle;
  flex-shrink: 0;
}

.t-avatar--circle {
  border-radius: 50%;
}

.t-avatar--square {
  border-radius: 6px;
}

/* Named Sizes */
.t-avatar--small {
  width: 24px;
  height: 24px;
  font-size: 11px;
}

.t-avatar--medium {
  width: 36px;
  height: 36px;
  font-size: 14px;
}

.t-avatar--large {
  width: 48px;
  height: 48px;
  font-size: 18px;
}

.t-avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.t-avatar-text {
  line-height: 1;
  text-transform: uppercase;
}

.t-avatar-icon {
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
