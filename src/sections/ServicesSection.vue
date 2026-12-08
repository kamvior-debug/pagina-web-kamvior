<script setup>
import { services } from '../data/services.js'
</script>

<template>
  <section id="servicios" class="section services" aria-labelledby="servicios-titulo">
    <svg class="edge edge-left" viewBox="0 0 240 420" aria-hidden="true">
      <path d="M210 20 C 80 80, 40 160, 120 230 S 40 340, 150 400" />
    </svg>
    <svg class="edge edge-right" viewBox="0 0 240 420" aria-hidden="true">
      <path d="M30 30 C 170 90, 200 170, 110 240 S 190 340, 70 410" />
    </svg>

    <div class="container">
      <div class="section-head">
        <p class="eyebrow">Nuestros servicios</p>
        <h2 id="servicios-titulo">Soluciones tecnológicas para tu negocio.</h2>
        <p class="lead">
          Software, automatización, reportes y páginas web, según lo que tu operación necesita.
        </p>
      </div>

      <ul class="grid">
        <li v-for="service in services" :key="service.id">
          <article class="card">
            <div class="copy">
              <p class="index">{{ service.index }}</p>
              <h3>{{ service.title }}</h3>
              <p>{{ service.text }}</p>
            </div>

            <div class="art" aria-hidden="true">
              <div v-if="service.id === 'agentes'" class="ui tasks">
                <header>
                  <svg viewBox="0 0 16 16"><path d="M8 1.2 9.4 6.6 14.8 8 9.4 9.4 8 14.8 6.6 9.4 1.2 8 6.6 6.6 Z" /></svg>
                  <span>Tareas</span>
                </header>
                <div class="row done"><i></i><span>Revisar datos</span><b>Listo</b></div>
                <div class="row done"><i></i><span>Comparar</span><b>Listo</b></div>
                <div class="row"><i class="wait"></i><span>Decidir</span><em></em></div>
              </div>

              <div v-else-if="service.id === 'chatbots'" class="ui chat">
                <span class="bubble back">Consulta</span>
                <span class="bubble front">Te respondo ahora</span>
                <span class="bubble type"><i></i><i></i><i></i></span>
              </div>

              <div v-else-if="service.id === 'automatizacion'" class="ui flow">
                <svg viewBox="0 0 180 140">
                  <path class="curve" d="M28 36 C 70 28, 96 58, 128 52" />
                  <path class="curve" d="M28 104 C 74 112, 96 78, 128 70" />
                  <path class="curve" d="M128 60 C 146 60, 154 70, 158 78" />
                  <circle cx="28" cy="36" r="9" />
                  <circle cx="28" cy="104" r="9" />
                  <circle cx="128" cy="60" r="10" />
                  <circle class="end" cx="158" cy="86" r="9" />
                </svg>
                <span class="tag a">Pedido</span>
                <span class="tag b">Revisión</span>
                <span class="tag c">Aviso</span>
              </div>

              <div v-else-if="service.id === 'reportes'" class="ui report">
                <header>
                  <span>Indicadores</span>
                  <em>Ej.</em>
                </header>
                <svg viewBox="0 0 150 78">
                  <rect class="bar" x="10" y="42" width="14" height="28" rx="3" />
                  <rect class="bar" x="32" y="28" width="14" height="42" rx="3" />
                  <rect class="bar" x="54" y="48" width="14" height="22" rx="3" />
                  <rect class="bar" x="76" y="18" width="14" height="52" rx="3" />
                  <rect class="bar" x="98" y="34" width="14" height="36" rx="3" />
                  <rect class="bar" x="120" y="24" width="14" height="46" rx="3" />
                  <path class="trend" pathLength="1" d="M17 46 C 39 30, 61 50, 83 22 S 127 28, 134 30" />
                </svg>
              </div>

              <div v-else-if="service.id === 'software'" class="ui app">
                <div class="side">
                  <i class="on"></i>
                  <i></i>
                  <i></i>
                  <i></i>
                </div>
                <div class="main">
                  <span class="field"></span>
                  <span class="table">
                    <b></b>
                    <b class="hot"></b>
                    <b></b>
                  </span>
                </div>
              </div>

              <div v-else class="ui page">
                <div class="chrome"><i></i><i></i><i></i><span></span></div>
                <div class="page-body">
                  <span class="navline"></span>
                  <span class="hero-block">
                    <em></em>
                    <b></b>
                  </span>
                  <span class="actions">
                    <i class="cta"></i>
                    <i></i>
                  </span>
                </div>
              </div>
            </div>
          </article>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.services {
  position: relative;
  overflow: hidden;
  background: #eef3fb;
}

.services h2 {
  color: var(--color-ink-950);
}

.services .lead {
  color: #3a4860;
}

.edge {
  position: absolute;
  width: 180px;
  height: auto;
  pointer-events: none;
  opacity: 0.45;
}

.edge path {
  fill: none;
  stroke: rgba(79, 70, 229, 0.35);
  stroke-width: 1.4;
  stroke-linecap: round;
}

.edge-left {
  top: 8%;
  left: -40px;
}

.edge-right {
  right: -36px;
  bottom: 4%;
}

.eyebrow {
  margin-bottom: 0.7rem;
  color: var(--color-indigo-600);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

.grid {
  display: grid;
  gap: 1.25rem;
}

.card {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(112px, 0.85fr);
  gap: 0.7rem;
  align-items: center;
  height: 100%;
  min-height: 196px;
  padding: 1rem 0.85rem 1rem 1.05rem;
  border: 1px solid rgba(248, 250, 252, 0.1);
  border-radius: 18px;
  background:
    linear-gradient(160deg, rgba(99, 102, 241, 0.1), transparent 46%),
    var(--color-ink-800);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.18);
  transition:
    transform var(--motion) var(--ease),
    border-color var(--motion) var(--ease),
    box-shadow var(--motion) var(--ease);
}

.copy p {
  color: var(--color-ice-200);
  font-size: 0.9rem;
  line-height: 1.45;
}

.index {
  color: var(--color-indigo-400);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.card h3 {
  margin: 0.2rem 0 0.4rem;
  color: var(--color-ice-50);
  font-size: 1.05rem;
}

.art {
  position: relative;
  height: 148px;
}

.ui {
  position: absolute;
  inset: 6px 2px 6px 4px;
  border: 1px solid rgba(248, 250, 252, 0.12);
  border-radius: 14px;
  background:
    linear-gradient(180deg, rgba(248, 250, 252, 0.06), transparent 30%),
    rgba(9, 14, 26, 0.72);
  box-shadow: 0 12px 22px rgba(0, 0, 0, 0.28);
  transition: transform var(--motion) var(--ease);
}

.tasks,
.report,
.app,
.page {
  display: flex;
  flex-direction: column;
  padding: 0.55rem;
}

.tasks header,
.report header {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  margin-bottom: 0.4rem;
  color: var(--color-ice-200);
  font-size: 0.68rem;
  font-weight: 700;
}

.tasks header svg {
  width: 12px;
  height: 12px;
  fill: var(--color-accent);
}

.row {
  display: grid;
  grid-template-columns: 12px 1fr auto;
  gap: 0.3rem;
  align-items: center;
  margin-top: 0.28rem;
  color: var(--color-ice-200);
  font-size: 0.64rem;
  font-weight: 600;
}

.row i {
  width: 10px;
  height: 10px;
  border: 1.5px solid rgba(34, 211, 238, 0.8);
  border-radius: 50%;
}

.row.done i {
  background: var(--color-accent);
  box-shadow: inset 0 0 0 2px var(--color-ink-950);
}

.row b {
  color: var(--color-accent);
  font-size: 0.6rem;
}

.row em {
  width: 36px;
  height: 4px;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--color-indigo-500), var(--color-accent));
  transition: width var(--motion) var(--ease);
}

.chat {
  background: transparent;
  border: 0;
  box-shadow: none;
}

.bubble {
  position: absolute;
  display: block;
  padding: 0.4rem 0.55rem;
  border-radius: 12px;
  font-size: 0.68rem;
  font-weight: 700;
  transition: transform var(--motion) var(--ease);
}

.bubble.back {
  top: 18px;
  left: 8px;
  border: 1px solid rgba(99, 102, 241, 0.35);
  background: rgba(18, 24, 43, 0.9);
  color: var(--color-ice-400);
  transform: rotate(-6deg);
}

.bubble.front {
  top: 52px;
  right: 6px;
  border: 1px solid rgba(34, 211, 238, 0.4);
  background: rgba(14, 21, 38, 0.94);
  color: var(--color-ice-50);
  box-shadow: 0 10px 18px rgba(0, 0, 0, 0.28);
}

.bubble.type {
  bottom: 14px;
  left: 18px;
  display: flex;
  gap: 0.2rem;
  background: rgba(99, 102, 241, 0.28);
}

.bubble.type i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--color-ice-50);
  animation: blink 1.2s ease-in-out infinite;
}

.bubble.type i:nth-child(2) { animation-delay: 0.15s; }
.bubble.type i:nth-child(3) { animation-delay: 0.3s; }

.flow {
  background: transparent;
  border: 0;
  box-shadow: none;
}

.flow svg {
  width: 100%;
  height: 100%;
}

.curve {
  fill: none;
  stroke: url(#svc-wire);
  stroke: rgba(34, 211, 238, 0.75);
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-dasharray: 4 6;
  animation: drift 7s linear infinite;
}

.flow circle {
  fill: rgba(99, 102, 241, 0.95);
  stroke: rgba(248, 250, 252, 0.35);
  stroke-width: 1.5;
}

.flow .end {
  fill: var(--color-accent);
}

.tag {
  position: absolute;
  color: var(--color-ice-200);
  font-size: 0.58rem;
  font-weight: 700;
}

.tag.a { top: 8px; left: 4px; }
.tag.b { top: 46%; right: 18px; }
.tag.c { bottom: 10px; left: 8px; }

.report em {
  margin-left: auto;
  color: var(--color-accent);
  font-style: normal;
  font-size: 0.6rem;
}

.report svg {
  width: 100%;
  height: auto;
  margin-top: auto;
}

.bar {
  fill: rgba(99, 102, 241, 0.92);
  transform-box: fill-box;
  transform-origin: bottom;
  transition: transform var(--motion) var(--ease);
}

.trend {
  fill: none;
  stroke: var(--color-accent);
  stroke-width: 2;
  stroke-linecap: round;
}

.app,
.page {
  flex-direction: row;
  gap: 0.4rem;
  transform: rotate(-4deg);
}

.side {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
  width: 28px;
  padding: 0.15rem;
  border-radius: 8px;
  background: rgba(248, 250, 252, 0.04);
}

.side i,
.chrome i,
.actions i {
  display: block;
  height: 14px;
  border-radius: 5px;
  background: rgba(248, 250, 252, 0.1);
}

.side i.on {
  background: var(--color-indigo-500);
}

.main,
.page-body {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 0.35rem;
  min-width: 0;
}

.field,
.navline,
.chrome span {
  height: 10px;
  border-radius: 999px;
  background: rgba(248, 250, 252, 0.14);
}

.table {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 0.28rem;
}

.table b {
  display: block;
  height: 16px;
  border-radius: 5px;
  background: rgba(248, 250, 252, 0.07);
  transition: background-color var(--motion) var(--ease);
}

.page {
  flex-direction: column;
}

.chrome {
  display: grid;
  grid-template-columns: 8px 8px 8px 1fr;
  gap: 0.25rem;
  align-items: center;
}

.chrome i {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.chrome i:first-child { background: var(--color-indigo-400); }
.chrome i:nth-child(2) { background: var(--color-accent); }

.hero-block {
  display: grid;
  flex: 1;
  grid-template-columns: 1fr 42px;
  gap: 0.35rem;
  align-items: center;
}

.hero-block em,
.hero-block b {
  display: block;
  border-radius: 6px;
}

.hero-block em {
  height: 28px;
  background: rgba(248, 250, 252, 0.1);
}

.hero-block b {
  height: 36px;
  background: linear-gradient(160deg, rgba(99, 102, 241, 0.7), rgba(34, 211, 238, 0.45));
}

.actions {
  display: flex;
  gap: 0.3rem;
}

.actions i {
  width: 36px;
}

.cta {
  background: var(--color-indigo-600) !important;
  transition: background-color var(--motion) var(--ease);
}

@keyframes blink {
  0%,
  100% { opacity: 0.35; }
  50% { opacity: 1; }
}

@keyframes drift {
  to { stroke-dashoffset: -60; }
}

@media (hover: hover) {
  .card:hover {
    transform: translateY(-6px);
    border-color: rgba(34, 211, 238, 0.45);
    box-shadow:
      0 18px 34px rgba(0, 0, 0, 0.32),
      0 0 0 1px rgba(99, 102, 241, 0.28);
  }

  .card:hover .tasks,
  .card:hover .report,
  .card:hover .app,
  .card:hover .page {
    transform: translateY(-3px) rotate(-1deg);
  }

  .card:hover .row em {
    width: 48px;
  }

  .card:hover .bubble.back {
    transform: translateY(-4px) rotate(-8deg);
  }

  .card:hover .bubble.front {
    transform: translateY(-3px);
  }

  .card:hover .bar:nth-child(odd) {
    transform: scaleY(1.08);
  }

  .card:hover .hot {
    background: rgba(99, 102, 241, 0.45);
  }

  .card:hover .cta {
    background: var(--color-accent) !important;
  }
}

@media (min-width: 720px) {
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (prefers-reduced-motion: reduce) {
  .card:hover,
  .card:hover .tasks,
  .card:hover .report,
  .card:hover .app,
  .card:hover .page,
  .card:hover .bubble.back,
  .card:hover .bubble.front,
  .card:hover .bar {
    transform: none;
  }
}
</style>
