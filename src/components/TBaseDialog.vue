<template>
  <div class="t-base-dialog br-8px mx-a">
    <div class="t-base-dialog-header fr ai-c jc-sb fg-8px btlr-8px btrr-8px px-4 py-4">
      <span class="fs-14px fw-7">{{title}}</span>
      <t-icon v-if="showCloseIcon" class="clickable" @click="emit('close')">fas fa-times@20px</t-icon>
    </div>
    <div class="fc fg-16px px-4 py-4" :style="bodyMaxHeight ? { maxHeight: bodyMaxHeight, overflowY: 'scroll' } : {}">
      <slot name="body"/>
    </div>
    <div class="t-base-dialog-footer fr ai-c jc-fe fg-4px px-4 py-4">
      <slot name="footer"/>
    </div>
  </div>
</template>
<script setup>
import {onMounted, onUnmounted} from 'vue'

const props = defineProps({
  title: String,
  bodyMaxHeight: String,
  showCloseIcon: {
    type: Boolean,
    default: true
  },
  closeOnEscapePressed: {
    type: Boolean,
    default: true
  }
})
const emit = defineEmits(['close'])

const onKeyDown = (e) => {
  if (e.key === 'Escape' && props.closeOnEscapePressed) {
    emit('close')
  }
}

onMounted(() => {
  window.addEventListener('keydown', onKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', onKeyDown)
})
</script>

<style scoped>
.t-base-dialog {
  background-color: var(--bg-surface, #fff);
  color: var(--text-main, #1f2328);
  border: 1px solid var(--border-color, #d0d7de);
  box-shadow: 0 1px 2px rgba(31,35,40,0.1), inset 0 2px 2px rgba(255,255,255,0.1);
}
.t-base-dialog-header {
  background-color: var(--bg-muted, #f6f8fa);
  border-bottom: 1px solid var(--border-color, #d0d7de);
}
.t-base-dialog-footer {
  border-top: 1px solid var(--border-color, #d0d7de);
}
</style>
