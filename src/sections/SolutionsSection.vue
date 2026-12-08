<script setup>
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { ChevronLeft, ChevronRight } from '@lucide/vue'
import { solutions } from '../data/solutions.js'
import { assetUrl } from '../data/site.js'

const page = ref(0)
const perPage = ref(1)
const drag = ref(null)

function measure() {
  const width = window.innerWidth
  perPage.value = width >= 1024 ? 3 : width >= 720 ? 2 : 1
  const max = Math.max(0, Math.ceil(solutions.length / perPage.value) - 1)
  if (page.value > max) page.value = max
}

const pageCount = computed(() => Math.max(1, Math.ceil(solutions.length / perPage.value)))
const atStart = computed(() => page.value <= 0)
const atEnd = computed(() => page.value >= pageCount.value - 1)
const status = computed(() => {
  const start = page.value * perPage.value
  const names = solutions.slice(start, start + perPage.value).map((item) => item.title)
  return `${names.join(', ')}. Página ${page.value + 1} de ${pageCount.value}.`
})

function go(next) {
  const max = pageCount.value - 1
  page.value = Math.min(max, Math.max(0, next))
}

function onKey(event) {
  if (event.key === 'ArrowRight') {
    event.preventDefault()
    go(page.value + 1)
  } else if (event.key === 'ArrowLeft') {
    event.preventDefault()
    go(page.value - 1)
  }
}

function onPointerDown(event) {
  if (event.pointerType === 'mouse' && event.button !== 0) return
  drag.value = event.clientX
  try {
    event.currentTarget.setPointerCapture(event.pointerId)
  } catch {
    drag.value = event.clientX
  }
}

function onPointerUp(event) {
  if (drag.value == null) return
  const delta = event.clientX - drag.value
  drag.value = null
  if (delta <= -56) go(page.value + 1)
  else if (delta >= 56) go(page.value - 1)
}

function onPointerCancel() {
  drag.value = null
}

onMounted(() => {
  measure()
  window.addEventListener('resize', measure)
})

onUnmounted(() => {
  window.removeEventListener('resize', measure)
})
</script>

<template>
  <section id="soluciones" class="section" aria-labelledby="soluciones-titulo">
    <div class="container">
      <div class="section-head">
        <h2 id="soluciones-titulo">Para quién está dirigido</h2>
        <p class="lead">
          Tecnología aplicada al trabajo de cada sector. El alcance y el precio se conversan antes de empezar.
        </p>
      </div>

      <div class="stage">
        <button class="nav prev" type="button" aria-label="Sectores anteriores" :disabled="atStart" @click="go(page - 1)">
          <ChevronLeft :size="28" :stroke-width="1.75" aria-hidden="true" />
        </button>
        <button class="nav next" type="button" aria-label="Sectores siguientes" :disabled="atEnd" @click="go(page + 1)">
          <ChevronRight :size="28" :stroke-width="1.75" aria-hidden="true" />
        </button>

      <div
        class="viewport"
        tabindex="0"
        role="region"
        aria-roledescription="carrusel"
        aria-label="Sectores"
        @keydown="onKey"
        @pointerdown="onPointerDown"
        @pointerup="onPointerUp"
        @pointercancel="onPointerCancel"
      >
        <div class="track" :style="{ '--page': page, '--per': perPage }">
          <article v-for="item in solutions" :key="item.id" class="slide">
            <img :src="assetUrl(item.image)" :alt="item.imageAlt" width="1400" height="788" />
            <div class="shade">
              <h3>{{ item.title }}</h3>
              <p>{{ item.text }}</p>
            </div>
          </article>
        </div>
      </div>
      </div>
      <p class="sr-only" aria-live="polite">{{ status }}</p>
    </div>
  </section>
</template>

<style scoped>
.stage {
  position: relative;
  margin-top: 1.75rem;
}

.nav {
  position: absolute;
  top: 50%;
  z-index: 2;
  display: grid;
  place-items: center;
  width: 56px;
  height: 56px;
  border: 0;
  border-radius: 50%;
  background: var(--color-ice-50);
  color: var(--color-ink-950);
  box-shadow: 0 10px 24px rgba(9, 14, 26, 0.28);
  transform: translateY(-50%);
}

.nav.prev {
  left: 0.7rem;
}

.nav.next {
  right: 0.7rem;
}

.nav:hover:not(:disabled) {
  background: #ffffff;
}

.nav:disabled {
  opacity: 0.4;
  cursor: default;
}

.viewport {
  overflow: hidden;
  touch-action: pan-y;
  cursor: grab;
  user-select: none;
}

.viewport:active {
  cursor: grabbing;
}

.track {
  display: flex;
  gap: 1rem;
  width: 100%;
  transform: translateX(calc(var(--page) * (-100% - 1rem)));
  transition: transform 420ms var(--ease);
}

.slide {
  position: relative;
  flex: 0 0 calc((100% - (var(--per) - 1) * 1rem) / var(--per));
  height: 24rem;
  overflow: hidden;
  border-radius: 18px;
}

.slide img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.shade {
  position: absolute;
  right: 0;
  bottom: 0;
  left: 0;
  padding: 4.5rem 1.15rem 1.15rem;
  background: linear-gradient(180deg, rgba(9, 14, 26, 0) 0%, rgba(9, 14, 26, 0.94) 58%);
}

.shade h3 {
  font-size: 1.25rem;
}

.shade p {
  margin-top: 0.35rem;
  color: var(--color-ice-200);
  font-size: 0.95rem;
}

@media (min-width: 720px) {
  .slide {
    height: 26rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .track {
    transition: none;
  }
}
</style>
