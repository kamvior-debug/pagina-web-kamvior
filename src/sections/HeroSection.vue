<script setup>
import { computed, onMounted, ref } from 'vue'

const px = ref(0)
const py = ref(0)
const reduceMotion = ref(false)

onMounted(() => {
  reduceMotion.value = window.matchMedia('(prefers-reduced-motion: reduce)').matches
})

const rigStyle = computed(() => ({
  transform: `translate3d(${px.value}px, ${py.value}px, 0)`,
}))

function onMove(event) {
  if (reduceMotion.value || event.pointerType !== 'mouse') return
  const box = event.currentTarget.getBoundingClientRect()
  px.value = ((event.clientX - box.left) / box.width - 0.5) * 14
  py.value = ((event.clientY - box.top) / box.height - 0.5) * 10
}

function onLeave() {
  px.value = 0
  py.value = 0
}
</script>

<template>
  <section id="inicio" class="section hero">
    <svg class="wires" viewBox="0 0 800 320" aria-hidden="true">
      <path d="M20 250 C 160 210, 240 290, 390 230 S 620 140, 790 180" />
      <path d="M60 290 C 220 250, 340 310, 500 250 S 700 190, 800 210" />
      <path d="M120 210 C 250 160, 360 200, 520 150 S 700 90, 800 120" />
    </svg>

    <div class="container hero-grid">
      <div class="hero-copy">
        <p class="kicker">AI · DATA · SOFTWARE</p>
        <h1>Tecnología que <span>transforma</span> tu negocio.</h1>
        <p class="lead">
          Desarrollamos soluciones digitales que simplifican tus procesos y se adaptan a tus necesidades.
        </p>
        <div class="actions">
          <a class="btn hero-cta" href="#servicios">
            Explorar soluciones
            <span aria-hidden="true">→</span>
          </a>
        </div>
        <p class="note">Soluciones para negocios de todos los tamaños.</p>
      </div>

      <figure
        class="stage"
        @pointermove="onMove"
        @pointerleave="onLeave"
      >
        <div class="scene">
          <div class="rig" :style="rigStyle" aria-hidden="true">
            <div class="glow"></div>
            <svg class="links" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
              <defs>
                <linearGradient id="hero-wire" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0" stop-color="#6366f1" />
                  <stop offset="1" stop-color="#22d3ee" />
                </linearGradient>
              </defs>
              <path d="M46 22 C 60 14, 70 10, 80 14" />
              <path d="M62 40 C 72 46, 78 54, 84 60" />
              <path d="M34 64 C 44 76, 54 84, 66 86" />
              <path d="M22 48 C 18 70, 28 86, 48 90" />
            </svg>

            <div class="slot dash">
              <article class="panel tilt">
                <div class="rail" aria-hidden="true">
                  <span class="on">
                    <svg viewBox="0 0 16 16"><path d="M2.5 7.2 8 2.8l5.5 4.4V13H9.2V9.2H6.8V13H2.5Z" /></svg>
                  </span>
                  <span>
                    <svg viewBox="0 0 16 16"><path d="M2 12.5h1.6V7H2Zm3.6 0h1.6V4.2H5.6Zm3.6 0H11V6.2H9.2Zm3.6 0h1.6V2.8H12.8Z" /></svg>
                  </span>
                  <span>
                    <svg viewBox="0 0 16 16"><path d="M8 8.2a2.1 2.1 0 1 0 0-4.2 2.1 2.1 0 0 0 0 4.2ZM3.2 12.6c.5-1.8 2.2-2.8 4.8-2.8s4.3 1 4.8 2.8Z" /></svg>
                  </span>
                  <span>
                    <svg viewBox="0 0 16 16"><path d="M9.1 1.6 4.2 8.2h2.6L6.4 14.4 12 7.2H9.2Z" /></svg>
                  </span>
                </div>
                <div class="dash-body">
                  <header class="panel-top">
                    <p>Resumen</p>
                    <span class="chip">Ejemplo</span>
                  </header>
                  <ul class="metrics">
                    <li>
                      <span>Ventas</span>
                      <strong>128</strong>
                    </li>
                    <li>
                      <span>Pedidos</span>
                      <strong>42</strong>
                    </li>
                    <li>
                      <span>Clientes</span>
                      <strong>16</strong>
                    </li>
                  </ul>
                  <svg class="chart" viewBox="0 0 280 112" preserveAspectRatio="none" aria-hidden="true">
                    <line class="gridline" x1="8" y1="28" x2="272" y2="28" />
                    <line class="gridline" x1="8" y1="58" x2="272" y2="58" />
                    <line class="gridline" x1="8" y1="88" x2="272" y2="88" />
                    <path class="area" d="M27 70 C 61 52, 95 74, 129 40 S 197 28, 241 46 V 100 H 27 Z" />
                    <rect class="bar" x="16" y="62" width="22" height="34" rx="4" />
                    <rect class="bar" x="50" y="46" width="22" height="50" rx="4" />
                    <rect class="bar" x="84" y="70" width="22" height="26" rx="4" />
                    <rect class="bar" x="118" y="34" width="22" height="62" rx="4" />
                    <rect class="bar" x="152" y="52" width="22" height="44" rx="4" />
                    <rect class="bar" x="186" y="22" width="22" height="74" rx="4" />
                    <rect class="bar" x="220" y="40" width="22" height="56" rx="4" />
                    <path
                      class="trend"
                      pathLength="1"
                      d="M27 70 C 61 52, 95 74, 129 40 S 197 28, 241 46"
                    />
                  </svg>
                </div>
              </article>
            </div>

            <div class="slot agent">
              <article class="panel">
                <header class="panel-top">
                  <span class="mark" aria-hidden="true">
                    <svg viewBox="0 0 16 16">
                      <path d="M8 1.2 9.4 6.6 14.8 8 9.4 9.4 8 14.8 6.6 9.4 1.2 8 6.6 6.6 Z" />
                    </svg>
                  </span>
                  <p>Agente</p>
                  <span class="live" aria-hidden="true"></span>
                </header>
                <p class="task">Revisar pedidos</p>
                <span class="meter" aria-hidden="true"><i></i></span>
                <p class="task quiet">Preparar aviso</p>
                <span class="meter short" aria-hidden="true"><i></i></span>
              </article>
            </div>

            <div class="slot chat">
              <article class="panel">
                <header class="panel-top">
                  <span class="mark" aria-hidden="true">
                    <svg viewBox="0 0 16 16">
                      <path d="M3 3.5h10v7H6.2L3 12.6Z" />
                    </svg>
                  </span>
                  <p>Chat</p>
                </header>
                <p class="bubble in">¿Hay stock del pedido?</p>
                <p class="bubble out">Lo estoy revisando</p>
                <p class="typing" aria-hidden="true"><i></i><i></i><i></i></p>
              </article>
            </div>

            <div class="slot flow">
              <article class="panel">
                <p class="flow-label">Automatización</p>
                <div class="steps">
                  <span class="node n1">Pedido</span>
                  <svg class="hop" viewBox="0 0 72 16" aria-hidden="true">
                    <path d="M2 8 H70" />
                    <circle class="bit" cx="8" cy="8" r="3" />
                  </svg>
                  <span class="node n2">Procesamiento</span>
                  <svg class="hop" viewBox="0 0 72 16" aria-hidden="true">
                    <path d="M2 8 H70" />
                    <circle class="bit late" cx="8" cy="8" r="3" />
                  </svg>
                  <span class="node n3">Completada</span>
                </div>
              </article>
            </div>
          </div>
        </div>
        <figcaption class="sr-only">
          Composición de ejemplo con un panel de ventas, pedidos y clientes, un agente que ejecuta tareas, un chat y un flujo de pedido, procesamiento y tarea completada. Las cifras son ilustrativas y no son resultados de un negocio.
        </figcaption>
      </figure>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  background:
    radial-gradient(ellipse 52% 68% at 84% 46%, rgba(99, 102, 241, 0.22), transparent 68%),
    radial-gradient(ellipse 28% 34% at 72% 78%, rgba(34, 211, 238, 0.12), transparent 72%),
    var(--color-bg);
}

.wires {
  position: absolute;
  right: -6%;
  bottom: -8%;
  width: min(760px, 72vw);
  height: auto;
  pointer-events: none;
}

.wires path {
  fill: none;
  stroke: url(#hero-wire);
  stroke: rgba(34, 211, 238, 0.28);
  stroke-width: 1.4;
  stroke-linecap: round;
}

.hero-grid {
  position: relative;
  z-index: 1;
  display: grid;
  gap: 2.2rem;
  align-items: center;
}

.hero-copy {
  position: relative;
  z-index: 2;
}

.kicker {
  display: inline-flex;
  margin-bottom: 1rem;
  padding: 0.38rem 0.8rem;
  border: 1px solid rgba(99, 102, 241, 0.55);
  border-radius: 999px;
  color: var(--color-ice-200);
  background: rgba(99, 102, 241, 0.12);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.16em;
}

.hero h1 {
  max-width: 11em;
  font-size: clamp(2.35rem, 4.6vw, 3.75rem);
  line-height: 1.04;
}

.hero h1 span {
  color: var(--color-indigo-400);
}

.hero .lead {
  max-width: 36rem;
  margin-top: 1.1rem;
  color: var(--color-ice-200);
  font-size: 1.05rem;
}

.actions {
  margin-top: 1.5rem;
}

.hero-cta {
  background: var(--button-hero-bg);
  color: var(--button-hero-fg);
  box-shadow: 0 12px 28px rgba(79, 70, 229, 0.32);
}

.hero-cta span {
  display: inline-block;
  transition: transform var(--motion) var(--ease);
}

.hero-cta:hover {
  background: var(--button-hero-bg-hover);
  color: var(--button-hero-fg);
  box-shadow: 0 16px 32px rgba(99, 102, 241, 0.38);
}

.hero-cta:hover span {
  transform: translateX(4px);
}

.hero-cta:focus-visible {
  outline-color: var(--color-ice-50);
}

.note {
  margin-top: 0.95rem;
  color: var(--color-ice-400);
  font-size: 0.95rem;
}

.stage {
  position: relative;
  margin: 0;
}

.scene {
  position: relative;
  height: 560px;
  perspective: 1200px;
  perspective-origin: 68% 42%;
}

.rig {
  position: absolute;
  inset: 0;
  transform-style: preserve-3d;
  transition: transform 180ms linear;
}

.glow {
  position: absolute;
  left: 14%;
  right: 4%;
  bottom: 7%;
  height: 72px;
  background: radial-gradient(ellipse, rgba(34, 211, 238, 0.42), rgba(99, 102, 241, 0.16) 46%, transparent 74%);
  filter: blur(8px);
  pointer-events: none;
}

.links {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.links path {
  fill: none;
  stroke: url(#hero-wire);
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-dasharray: 3 7;
  vector-effect: non-scaling-stroke;
  animation: drift 9s linear infinite;
}

.slot {
  position: absolute;
  animation:
    bob 7.5s ease-in-out infinite,
    arrive 0.75s var(--ease) backwards;
}

.panel {
  height: 100%;
  border: 1px solid rgba(248, 250, 252, 0.16);
  border-radius: 18px;
  background:
    linear-gradient(180deg, rgba(248, 250, 252, 0.07), transparent 28%),
    rgba(14, 21, 38, 0.78);
  box-shadow:
    0 22px 44px rgba(0, 0, 0, 0.38),
    inset 0 1px 0 rgba(248, 250, 252, 0.16);
  backdrop-filter: blur(12px);
}

.dash {
  left: 0;
  top: 0;
  width: 100%;
  height: 292px;
  z-index: 2;
}

.dash .tilt {
  display: flex;
  gap: 0.5rem;
  padding: 0.65rem;
  transform: none;
  transform-origin: center right;
}

.agent {
  top: 214px;
  right: 0;
  width: 62%;
  z-index: 4;
  animation-delay: -2.2s, 0.12s;
}

.chat {
  top: 318px;
  right: auto;
  left: 0;
  width: 68%;
  z-index: 5;
  animation-delay: -4s, 0.24s;
}

.flow {
  left: 0;
  bottom: 0;
  width: 100%;
  z-index: 6;
  animation-delay: -1.2s, 0.34s;
}

.rail {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.rail span {
  display: grid;
  width: 26px;
  height: 26px;
  place-items: center;
  border-radius: 8px;
  background: rgba(248, 250, 252, 0.08);
}

.rail svg {
  width: 13px;
  height: 13px;
  fill: rgba(248, 250, 252, 0.72);
}

.rail span.on {
  background: var(--color-indigo-600);
  box-shadow: 0 0 12px rgba(99, 102, 241, 0.55);
}

.rail span.on svg {
  fill: var(--color-ice-50);
}

.dash-body {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-width: 0;
  gap: 0.45rem;
}

.panel-top,
.agent .panel-top,
.chat .panel-top {
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.panel-top p,
.flow-label {
  font-size: 0.78rem;
  font-weight: 700;
}

.chip {
  padding: 0.12rem 0.4rem;
  border: 1px solid rgba(34, 211, 238, 0.55);
  border-radius: 999px;
  color: var(--color-accent);
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.04em;
}

.metrics {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.35rem;
}

.metrics li {
  padding: 0.35rem 0.4rem 0.4rem;
  border: 1px solid rgba(248, 250, 252, 0.08);
  border-radius: 10px;
  background: rgba(9, 14, 26, 0.45);
}

.metrics span {
  display: block;
  color: var(--color-ice-200);
  font-size: 0.62rem;
  font-weight: 600;
}

.metrics strong {
  font-size: 0.95rem;
  letter-spacing: -0.03em;
}

.chart {
  display: block;
  width: 100%;
  flex: 1;
  min-height: 96px;
}

.gridline {
  stroke: rgba(248, 250, 252, 0.08);
  stroke-width: 1;
}

.area {
  fill: rgba(34, 211, 238, 0.16);
}

.bar {
  fill: rgba(99, 102, 241, 0.9);
  transform-box: fill-box;
  transform-origin: bottom;
  animation: grow 0.8s var(--ease) backwards;
}

.bar:nth-child(4) { animation-delay: 0.05s; }
.bar:nth-child(5) { animation-delay: 0.1s; }
.bar:nth-child(6) { animation-delay: 0.15s; }
.bar:nth-child(7) { animation-delay: 0.2s; }
.bar:nth-child(8) { animation-delay: 0.25s; }
.bar:nth-child(9) { animation-delay: 0.3s; }
.bar:nth-child(10) { animation-delay: 0.35s; }

.trend {
  fill: none;
  stroke: var(--color-accent);
  stroke-width: 2.4;
  stroke-linecap: round;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  animation: draw 1.3s var(--ease) 0.25s forwards;
}

.agent .panel,
.chat .panel,
.flow .panel {
  padding: 0.7rem 0.75rem 0.75rem;
}

.mark {
  display: grid;
  width: 18px;
  height: 18px;
  place-items: center;
}

.mark svg {
  width: 14px;
  height: 14px;
  fill: var(--color-accent);
}

.live {
  width: 7px;
  height: 7px;
  margin-left: auto;
  border-radius: 50%;
  background: var(--color-accent);
  box-shadow: 0 0 8px var(--color-accent);
}

.task {
  margin-top: 0.45rem;
  color: var(--color-ice-200);
  font-size: 0.75rem;
  font-weight: 600;
}

.task.quiet {
  color: var(--color-ice-400);
}

.meter {
  display: block;
  height: 5px;
  margin-top: 0.28rem;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(248, 250, 252, 0.1);
}

.meter i {
  display: block;
  width: 72%;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--color-indigo-500), var(--color-accent));
  animation: fill 1.5s var(--ease) backwards;
}

.meter.short i {
  width: 46%;
  animation-delay: 0.2s;
}

.bubble {
  max-width: 92%;
  margin-top: 0.45rem;
  padding: 0.38rem 0.55rem;
  border-radius: 12px;
  font-size: 0.72rem;
  font-weight: 600;
  line-height: 1.35;
}

.bubble.in {
  border: 1px solid rgba(99, 102, 241, 0.4);
  background: rgba(99, 102, 241, 0.22);
}

.bubble.out {
  margin-left: auto;
  border: 1px solid rgba(34, 211, 238, 0.35);
  background: rgba(34, 211, 238, 0.14);
  color: var(--color-ice-50);
}

.typing {
  display: flex;
  gap: 0.22rem;
  width: fit-content;
  margin-top: 0.45rem;
  margin-left: auto;
  padding: 0.42rem 0.5rem;
  border-radius: 999px;
  background: rgba(248, 250, 252, 0.08);
}

.typing i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--color-accent);
  animation: blink 1.2s ease-in-out infinite;
}

.typing i:nth-child(2) { animation-delay: 0.15s; }
.typing i:nth-child(3) { animation-delay: 0.3s; }

.flow .panel {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 0.45rem;
}

.steps {
  display: grid;
  grid-template-columns: auto 1fr auto 1fr auto;
  gap: 0.35rem;
  align-items: center;
}

.node {
  padding: 0.28rem 0.45rem;
  border: 1px solid rgba(248, 250, 252, 0.14);
  border-radius: 999px;
  background: rgba(9, 14, 26, 0.45);
  color: var(--color-ice-200);
  font-size: 0.68rem;
  font-weight: 700;
  opacity: 0.45;
}

.n1 { animation: wake 0.45s ease 0.35s forwards; }
.n2 { animation: wake 0.45s ease 0.9s forwards; }
.n3 { animation: wake 0.45s ease 1.45s forwards; }

.hop {
  width: 100%;
  height: 16px;
}

.hop path {
  fill: none;
  stroke: rgba(34, 211, 238, 0.7);
  stroke-width: 1.5;
  stroke-dasharray: 4 5;
}

.bit {
  fill: var(--color-accent);
  offset-path: path('M2 8 H70');
  animation: travel 2.2s linear infinite;
}

.bit.late {
  animation-delay: 0.7s;
}

@keyframes bob {
  0%,
  100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

@keyframes arrive {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes drift {
  to { stroke-dashoffset: -80; }
}

@keyframes grow {
  from { transform: scaleY(0.15); }
}

@keyframes draw {
  to { stroke-dashoffset: 0; }
}

@keyframes fill {
  from { width: 14%; }
}

@keyframes blink {
  0%,
  100% { opacity: 0.3; }
  50% { opacity: 1; }
}

@keyframes wake {
  to {
    opacity: 1;
    border-color: rgba(34, 211, 238, 0.7);
    color: var(--color-ice-50);
  }
}

@keyframes travel {
  to { offset-distance: 100%; }
}

@media (min-width: 960px) {
  .hero-grid {
    grid-template-columns: minmax(0, 0.45fr) minmax(0, 0.55fr);
    gap: 1.25rem;
  }

  .stage {
    mask-image: linear-gradient(90deg, transparent, #000 18%);
  }

  .scene {
    height: 520px;
  }

  .dash {
    top: 4%;
    width: 70%;
    height: 84%;
  }

  .dash .tilt {
    transform: rotateY(-17deg) rotateX(7deg);
  }

  .agent {
    top: 0;
    right: 3%;
    width: 38%;
  }

  .chat {
    top: 39%;
    right: 0;
    left: auto;
    width: 36%;
  }

  .flow {
    left: 2%;
    bottom: 0;
    width: 86%;
  }
}

@media (max-width: 959px) {
  .stage {
    overflow: hidden;
  }
}

@media (prefers-reduced-motion: reduce) {
  .rig {
    transform: none !important;
  }
}
</style>
