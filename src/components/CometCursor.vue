
<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import gsap from 'gsap'

const canvasRef = ref(null)

let ctx
let width = 0
let height = 0
let dpr = 1
let ticker
let resizeObserver

const particles = []

const MAX_PARTICLES = 180
const PARTICLE_RATE = 3

let lastX = 0
let lastY = 0
let lastTime = 0
let lastEmission = 0

const pointer = {
  x: 0,
  y: 0,
  active: false
}

function resizeCanvas() {
  const canvas = canvasRef.value
  if (!canvas || !ctx) return

  dpr = Math.min(window.devicePixelRatio || 1, 2)
  width = window.innerWidth
  height = window.innerHeight

  canvas.width = width * dpr
  canvas.height = height * dpr
  canvas.style.width = `${width}px`
  canvas.style.height = `${height}px`

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
}

function createParticle(x, y, speed, directionX, directionY) {
  if (particles.length >= MAX_PARTICLES) return

  const angle =
    Math.atan2(directionY, directionX) +
    Math.PI +
    (Math.random() - 0.5) * 1.8

  const velocity = 0.5 + Math.random() * 2 + speed * 0.025

  particles.push({
    x: x + (Math.random() - 0.5) * 5,
    y: y + (Math.random() - 0.5) * 5,

    vx: Math.cos(angle) * velocity,
    vy: Math.sin(angle) * velocity,

    size: 0.6 + Math.random() * 2.2,
    life: 1,
    decay: 0.018 + Math.random() * 0.025,

    glow: Math.random() * 5 + 2
  })
}

function handleTouchStart(event) {
  const touch = event.touches[0]
  if (!touch) return

  pointer.active = false

  lastX = touch.clientX
  lastY = touch.clientY
  lastTime = performance.now()
}

function handlePointerMove(event) {
  const x = event.clientX
  const y = event.clientY
  const now = performance.now()

  if (!pointer.active) {
    pointer.x = x
    pointer.y = y
    lastX = x
    lastY = y
    lastTime = now
    pointer.active = true
    return
  }

  const dx = x - lastX
  const dy = y - lastY
  const distance = Math.hypot(dx, dy)
  const elapsed = Math.max(now - lastTime, 1)
  const speed = distance / elapsed

  // Emisión proporcional al movimiento
  if (distance > 1 && now - lastEmission > 10) {
    const count = Math.min(
      PARTICLE_RATE + Math.floor(speed * 2),
      9
    )

    for (let i = 0; i < count; i++) {
      createParticle(
        x,
        y,
        speed,
        dx,
        dy
      )
    }

    lastEmission = now
  }

  lastX = x
  lastY = y
  lastTime = now
}
function handleTouchMove(event) {
  const touch = event.touches[0]

  if (!touch) return

  handlePointerMove({
    clientX: touch.clientX,
    clientY: touch.clientY
  })
}

function handlePointerLeave() {
  pointer.active = false
}

function drawParticles() {
  if (!ctx) return

  ctx.clearRect(0, 0, width, height)

  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i]

   
    p.x += p.vx
    p.y += p.vy

    p.vx *= 0.985
    p.vy *= 0.985

    p.life -= p.decay

    if (p.life <= 0) {
      particles.splice(i, 1)
      continue
    }

   const alpha = p.life * 0.75

// Sombra negra para mantener el contraste sobre fotografías claras
ctx.beginPath()
ctx.arc(
  p.x,
  p.y,
  p.size * p.life + 1.5,
  0,
  Math.PI * 2
)
ctx.fillStyle = `rgba(0, 0, 0, ${alpha * 0.45})`
ctx.shadowColor = 'rgba(0, 0, 0, 0.7)'
ctx.shadowBlur = 5
ctx.fill()

// Halo plateado
ctx.shadowBlur = 0
ctx.beginPath()
ctx.arc(p.x, p.y, p.size + p.glow * 0.4, 0, Math.PI * 2)
ctx.fillStyle = `rgba(190, 200, 215, ${alpha * 0.10})`
ctx.fill()

// Núcleo luminoso
ctx.beginPath()
ctx.arc(p.x, p.y, p.size * p.life, 0, Math.PI * 2)
ctx.fillStyle = `rgba(225, 230, 238, ${alpha})`
ctx.fill()
  }

  // Pequeño núcleo luminoso del cursor
  if (pointer.active) {
    const gradient = ctx.createRadialGradient(
      lastX, lastY, 0,
      lastX, lastY, 9
    )

    gradient.addColorStop(0, 'rgba(255,255,255,0.65)')
    gradient.addColorStop(0.35, 'rgba(220,225,235,0.18)')
    gradient.addColorStop(1, 'rgba(220,225,235,0)')

    ctx.beginPath()
    ctx.arc(lastX, lastY, 9, 0, Math.PI * 2)
    ctx.fillStyle = gradient
    ctx.fill()
  }
}

function cleanup() {
  if (ticker) {
    gsap.ticker.remove(ticker)
  }

  window.removeEventListener('touchstart', handleTouchStart)
  nada
  window.removeEventListener(
    'pointerdown',
    handlePointerMove
  )

  window.removeEventListener(
    'pointermove',
    handlePointerMove
  )

  window.removeEventListener(
    'touchmove',
    handleTouchMove
  )

  window.removeEventListener(
    'pointerup',
    handlePointerLeave
  )

  window.removeEventListener(
    'pointercancel',
    handlePointerLeave
  )

  window.removeEventListener(
    'blur',
    handlePointerLeave
  )

  resizeObserver?.disconnect()
  particles.length = 0
}


onMounted(() => {
    console.log('COMET MOUNTED')

console.log(
  'Reduced motion:',
  window.matchMedia('(prefers-reduced-motion: reduce)').matches
)
  const reducedMotion = window.matchMedia(
    '(prefers-reduced-motion: reduce)'
  ).matches

  if (reducedMotion) return

  const canvas = canvasRef.value
  if (!canvas) return

  ctx = canvas.getContext('2d')
  if (!ctx) return

  resizeCanvas()

  resizeObserver = new ResizeObserver(resizeCanvas)
  resizeObserver.observe(document.documentElement)

window.addEventListener(
  'touchstart',
  handleTouchStart,
  { passive: true }
)

  window.addEventListener(
    'pointerdown',
    handlePointerMove,
    { passive: true }
  )

  window.addEventListener(
    'pointermove',
    handlePointerMove,
    { passive: true }
  )

  window.addEventListener(
    'pointerup',
    handlePointerLeave
  )

  window.addEventListener(
  'touchmove',
  handleTouchMove,
  { passive: true }
)

  window.addEventListener(
    'pointercancel',
    handlePointerLeave
  )

  window.addEventListener('blur', handlePointerLeave)

  ticker = drawParticles
  gsap.ticker.add(ticker)
})


onBeforeUnmount(cleanup)
</script>

<template>
  <canvas
    ref="canvasRef"
    class="comet-cursor"
    aria-hidden="true"
  />
</template>

<style scoped>
.comet-cursor {
  position: fixed;
  inset: 0;
  z-index: 9999;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
   
}

</style>
