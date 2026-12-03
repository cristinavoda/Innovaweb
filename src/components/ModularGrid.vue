<template>
  <section class="modular-grid">
    <div
      v-for="(item, index) in 9"
      :key="index"
      class="grid-item"
      :class="getSize(index)"
      ref="gridItems"
    >
      <div class="image" :style="{ backgroundImage: `url(${images[index % images.length]})` }"></div>
      <div class="text">
        <h3>{{ titles[index] }}</h3>
        <p>{{ descriptions[index] }}</p>
      </div>
    </div>
  </section>
</template>

<script>
import { ref, onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

export default {
  setup() {
    const gridItems = ref([])

    const images = [
      '/images/mod1.png', '/images/mod2.jpg', '/images/mod3.jpg',
      '/images/mod4.png', '/images/mod5.jpg', '/images/mod6.jpg',
      '/images/mod7.png', '/images/mod8.jpg', '/images/mod9.jpg'
    ]

    const titles = [
      'Diseño Creativo', 'Innovación Digital', 'Experiencia Visual',
      'Soluciones Web', 'Branding Único', 'Arte y Funcionalidad', 'Marketing ',
      'Estrategia Digital', 'Tecnología Moderna', 'Impacto Visual'
    ]

    const descriptions = [
      'Creamos proyectos únicos y originales: UI/UX-interfaz impactante y navegación intuitiva.Accesibilidad — Para todos los usuarios y dispositivos.Responsive — Perfecto en pantallas grandes y pequeñas.SEO & Rendimiento — Optimizado para buscadores y velocidad',
      'Tu marca destacará con estilo propio.',
      'Experiencias digitales que emocionan.',
      'Webs intuitivas y funcionales.',
      'Identidad de marca coherente y atractiva.',
       'Combinamos arte y funcionalidad.',
      'Soluciones de marketing al servicio de tus ideas.',
      'Estrategias que impulsan resultados.',
      'Impacto visual memorable para tu público.Experiencias interactivas y envolventes usando Three.js y animaciones en Canvas.Efectos dinámicos y microinteracciones que captan la atención desde el primer segundo.Diseñado para que cada visita sea inolvidable y futurista.'
    ]

    const getSize = (index) => {
      const sizes = ['large', 'small', 'small', 'medium','small',  'small',  'large', 'small']
      return sizes[index % sizes.length]
    }

    onMounted(() => {
      gridItems.value.forEach((el) => {
        
        gsap.from(el, {
          scrollTrigger: {
            trigger: el,
            start: 'top 85%',
            toggleActions: 'play none none reverse',
          },
          opacity: 0,
          y: 100,
          rotateX: gsap.utils.random(-10, 10),
          rotateY: gsap.utils.random(-10, 10),
          scale: 0.9,
          duration: 1.2,
          ease: 'power3.out',
        })
 el.addEventListener('mousemove', (e) => {
    const rect = el.getBoundingClientRect()
    const x = e.clientX - rect.left
    const y = e.clientY - rect.top
    const centerX = rect.width / 2
    const centerY = rect.height / 2
    const rotateY = (x - centerX) / centerX * 10 
    const rotateX = -(y - centerY) / centerY * 10

    gsap.to(el, { rotateY: rotateY, rotateX: rotateX, transformPerspective: 600, transformOrigin: 'center', duration: 0.3 })
  })

  el.addEventListener('mouseleave', () => {
    gsap.to(el, { rotateY: 0, rotateX: 0, duration: 0.6, ease: 'power3.out' })
    gsap.to(image, { x: 0, scale: 1, duration: 0.8, ease: 'power3.out' })
  })

  el.addEventListener('mouseenter', () => {
    gsap.to(image, { x: 10, scale: 1.05, duration: 0.8, ease: 'power3.out' })
  })

        
        el.addEventListener('mouseenter', () => {
          gsap.to(el.querySelector('.image'), { x: 10, scale: 1.05, duration: 0.8, ease: 'power3.out' })
        })
        el.addEventListener('mouseleave', () => {
          gsap.to(el.querySelector('.image'), { x: 0, scale: 1, duration: 0.8, ease: 'power3.out' })
        })
      })
    })

    return { gridItems, getSize, images, titles, descriptions }
  },
}
</script>

<style scoped>
.modular-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 220px;
  gap: 1rem;
  padding: 2rem;
  perspective: 1200px;
  background: linear-gradient(135deg, #ebf4f7, #efefef);
}

.grid-item {
  display: flex;
  position: relative;
  flex-direction: column;
  overflow: hidden;
  border-radius: px;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(0,0,0,0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.grid-item:hover {
  transform: scale(1.03);
}

.grid-item.large { grid-column: span 2; grid-row: span 2; }
.grid-item.medium { grid-column: span 2; grid-row: span 1; }
.grid-item.small { grid-column: span 1; grid-row: span 1; }

.image {
  width: 100%;
  height: 500px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  transition: transform 0.8s ease;
}

.text {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  padding: 1rem;
  background: rgba(255,255,255,0.25);
}

.text h3 {
  color: darkcyan;
  margin-bottom: 0.4rem;
}

.text p {
  font-size: 0.9rem;
  color: #444;
  opacity: 0.9;
}
@media (max-width: 1024px) {
  .modular-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 780px) {
  .modular-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    grid-auto-rows: auto;
    gap: 1.5rem;
    padding: 1rem;
    perspective: none;
  }

  .grid-item,
  .grid-item.large,
  .grid-item.medium,
  .grid-item.small {
    grid-column: 1 / -1;
    grid-row: auto;
    width: 100%;
    height: auto;
    min-width: 0;
  }

  .grid-item .image {
    width: 100%;
    height: 220px;
    flex-shrink: 0;
  }

  .grid-item .text {
    width: 100%;
    padding: 1.25rem;
    box-sizing: border-box;
    background: #fff;
  }

  .grid-item .text h3 {
    margin-top: 0;
  }

  .grid-item .text p {
    line-height: 1.6;
  }
}
</style>
