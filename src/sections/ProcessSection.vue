<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import { steps } from '../data/content.js'

const samples = 72
const start = 10
const span = 76
const mid = 50
const amp = 16

const wave = Array.from({ length: samples + 1 }, (_, index) => {
  const t = index / samples
  const x = start + span * t
  const y = mid + amp * Math.cos(Math.PI * t * 3)
  return `${x.toFixed(2)} ${y.toFixed(2)}`
}).join(' L ')

const places = steps.map((_, index) => {
  const t = index / (steps.length - 1)
  const x = start + span * t
  const y = mid + amp * Math.cos(Math.PI * index)
  return { x: `${x.toFixed(2)}%`, y: `${y.toFixed(2)}%` }
})

const pathRef = ref(null)
const drawn = ref(false)
let observer

onMounted(() => {
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) {
    drawn.value = true
    return
  }

  observer = new IntersectionObserver(
    ([entry]) => {
      drawn.value = entry.isIntersecting
    },
    { threshold: 0.35 },
  )

  if (pathRef.value) observer.observe(pathRef.value)
})

onUnmounted(() => observer?.disconnect())
</script>

<template>
  <section class="section" aria-labelledby="proceso-titulo">
    <div class="container">
      <div class="section-head">
        <h2 id="proceso-titulo">Cómo trabajamos</h2>
        <p class="lead">Cuatro pasos, de la primera conversación a la puesta en marcha.</p>
      </div>

      <div ref="pathRef" class="path" :class="{ 'is-drawn': drawn }">
        <svg class="line" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
          <defs>
            <linearGradient id="proceso-trazo" x1="0" y1="0" x2="1" y2="0">
              <stop offset="0" stop-color="#6366F1" />
              <stop offset="1" stop-color="#22D3EE" />
            </linearGradient>
          </defs>
          <path
            :d="`M ${wave}`"
            fill="none"
            stroke="url(#proceso-trazo)"
            stroke-width="2.5"
            stroke-linecap="round"
            stroke-linejoin="round"
            vector-effect="non-scaling-stroke"
            pathLength="1"
          />
        </svg>

        <ol class="steps">
          <li
            v-for="(step, index) in steps"
            :key="step.title"
            :class="index % 2 === 0 ? 'is-low' : 'is-high'"
            :style="{ '--x': places[index].x, '--y': places[index].y }"
          >
            <span class="knot" aria-hidden="true">0{{ index + 1 }}</span>
            <div class="copy">
              <h3>{{ step.title }}</h3>
              <p>{{ step.text }}</p>
            </div>
          </li>
        </ol>
      </div>
    </div>
  </section>
</template>

<style scoped>
.section {
  background: #eef3fb;
}

.section h2,
.section h3 {
  color: var(--color-ink-950);
}

.lead,
.copy p {
  color: #3a4860;
}

.path {
  position: relative;
}

.line {
  display: none;
}

.line path {
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
}

.path.is-drawn .line path {
  animation: draw 1.6s ease forwards;
}

.steps {
  position: relative;
  display: grid;
  gap: 1.75rem;
}

.steps::before {
  content: "";
  position: absolute;
  top: 1.35rem;
  bottom: 1.35rem;
  left: 1.3rem;
  width: 2px;
  border-radius: 999px;
  background: linear-gradient(180deg, var(--color-primary), var(--color-accent));
  transform: scaleY(0);
  transform-origin: top;
}

.path.is-drawn .steps::before {
  animation: grow 1.2s ease forwards;
}

li {
  display: grid;
  grid-template-columns: 2.7rem minmax(0, 1fr);
  gap: 0.9rem;
  align-items: start;
}

.knot {
  display: grid;
  place-items: center;
  width: 2.7rem;
  height: 2.7rem;
  border: 2px solid var(--color-primary);
  border-radius: 50%;
  background: #ffffff;
  color: var(--color-ink-950);
  font-size: 0.78rem;
  font-weight: 700;
  position: relative;
  z-index: 1;
}

h3 {
  font-size: 1.05rem;
}

.copy p {
  margin-top: 0.25rem;
  color: #3a4860;
}

@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}

@keyframes grow {
  to {
    transform: scaleY(1);
  }
}

@media (min-width: 860px) {
  .path {
    height: 34rem;
  }

  .line {
    display: block;
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }

  .steps {
    position: absolute;
    inset: 0;
    display: block;
  }

  .steps::before {
    display: none;
  }

  li {
    position: absolute;
    left: var(--x);
    top: var(--y);
    display: block;
    width: 0;
    height: 0;
  }

  .knot {
    position: absolute;
    transform: translate(-50%, -50%);
  }

  .copy {
    position: absolute;
    z-index: 1;
    width: 15rem;
  }

  .is-high .copy {
    left: 50%;
    bottom: 2.1rem;
    transform: translateX(-50%);
    text-align: center;
  }

  .is-low .copy {
    left: 50%;
    top: 2.1rem;
    transform: translateX(-50%);
    text-align: center;
  }

  li:first-child .copy {
    left: 0;
    transform: none;
    text-align: left;
  }

  li:last-child .copy {
    left: auto;
    right: 0;
    width: 16rem;
    transform: none;
    text-align: right;
  }
}

@media (prefers-reduced-motion: reduce) {
  .line path {
    stroke-dashoffset: 0;
    animation: none;
  }

  .steps::before {
    transform: none;
    animation: none;
  }
}
</style>
