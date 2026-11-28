<template>
  <div class="t-switch fr ai-c" :class="disabled ? 'is-disabled' : 'clickable'">
    <span
      role="switch"
      :aria-checked="!!modelValue"
      :aria-disabled="disabled || undefined"
      tabindex="0"
      class="t-switch-track"
      :class="{ 'is-checked': modelValue }"
      @click="toggle"
      @keydown.space.prevent="toggle"
      @keydown.enter.prevent="toggle"
    >
      <span class="t-switch-thumb" />
    </span>
    <span v-if="label" class="t-switch-label ml-2" @click="toggle">{{ label }}</span>
  </div>
</template>

<script setup>
const props = defineProps({
  label: String,
  modelValue: Boolean,
  disabled: Boolean,
})
const emit = defineEmits(['update:modelValue'])

const toggle = () => {
  if (props.disabled) return
  emit('update:modelValue', !props.modelValue)
}
</script>

<style scoped>
.t-switch.is-disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.t-switch-track {
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  flex-shrink: 0;
  width: 40px;
  height: 22px;
  padding: 2px;
  border-radius: 9999px;
  background-color: var(--border-subtle, #94a3b8);
  transition: background-color 0.2s ease;
}

.t-switch-track.is-checked {
  background-color: var(--color-primary, #1271ff);
}

.t-switch-thumb {
  display: block;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background-color: #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.25);
  transform: translateX(0);
  transition: transform 0.2s ease;
}

.t-switch-track.is-checked .t-switch-thumb {
  transform: translateX(18px);
}

.t-switch-label {
  user-select: none;
  color: var(--text-main, inherit);
}
</style>
