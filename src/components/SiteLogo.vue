<script setup>
import { computed, ref } from 'vue'
import { assetUrl } from '../data/site.js'

const props = defineProps({
  priority: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['missing'])
const missing = ref(false)
const src = computed(() => `${assetUrl('brand/kamvior-logo-light.png')}?v=10`)

function onError() {
  missing.value = true
  emit('missing')
}
</script>

<template>
  <span class="site-logo">
    <img
      v-if="!missing"
      :src="src"
      alt=""
      width="966"
      height="244"
      :fetchpriority="priority ? 'high' : 'low'"
      :loading="priority ? 'eager' : 'lazy'"
      decoding="async"
      @error="onError"
    />
    <span v-else class="site-logo-fallback" aria-hidden="true">KAMV<span>I</span>OR</span>
  </span>
</template>

<style scoped>
.site-logo {
  display: block;
}

.site-logo img {
  width: auto;
  height: auto;
  max-width: min(268px, 54vw);
  max-height: 58px;
  aspect-ratio: 966 / 244;
  object-fit: contain;
}

.site-logo-fallback {
  display: inline-block;
  color: var(--color-text);
  font-weight: 700;
  letter-spacing: 0.12em;
  font-size: 1.15rem;
}

.site-logo-fallback span {
  color: var(--color-accent);
}
</style>
