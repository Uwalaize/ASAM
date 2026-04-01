<template>
  <section class="hero">
    <!-- Background Slideshow -->
    <div class="hero-slideshow">
      <div
        v-for="(slide, index) in slides"
        :key="index"
        class="slide"
        :class="{ active: currentSlide === index }"
        :style="{ backgroundImage: `url(${slide.image})` }"
      ></div>
    </div>

    <!-- Overlay Gradient -->
    <div class="hero-overlay"></div>

    <!-- Floating Electrical Elements -->
    <div class="floating-elements">
      <div
        class="floating-icon"
        v-for="(icon, idx) in floatingIcons"
        :key="idx"
        :style="icon.style"
      >
        <i :class="icon.icon"></i>
      </div>
    </div>

    <div class="container">
      <div class="hero-content">
        <!-- Badge -->
        <div class="hero-badge" data-aos="fade-down" data-aos-duration="800">
          <span class="badge-pulse">
            <i class="fas fa-certificate"></i> {{ $t('hero.badge_year') }}
          </span>
          <span class="badge-premium">
            <i class="fas fa-trophy"></i> {{ $t('hero.badge_registered') }}
          </span>
        </div>

        <!-- Main Title with Typewriter Effect -->
        <h1 data-aos="fade-up" data-aos-duration="1000">
          <span class="title-line">{{ $t('hero.title_line') }}</span>
          <span class="title-highlight">{{ $t('hero.title_highlight') }}</span>
        </h1>

        <!-- Dynamic Subtitle -->
        <div class="dynamic-text" data-aos="fade-up" data-aos-delay="200">
          <span class="static-text">{{ $t('hero.static_text') }}</span>
          <span class="animated-text">{{ animatedText }}</span>
          <span class="cursor">|</span>
        </div>

        <!-- Description -->
        <p class="hero-description" data-aos="fade-up" data-aos-delay="400">
          {{ $t('hero.description') }}
        </p>

        <!-- CTA Buttons -->
        <div class="hero-buttons" data-aos="fade-up" data-aos-delay="600">
          <router-link to="/projects" class="btn btn-primary-custom btn-lg">
            <i class="fas fa-chart-line"></i> {{ $t('hero.btn_projects') }}
            <span class="btn-overlay"></span>
          </router-link>

          <a href="#contact" class="btn btn-outline-custom btn-lg">
            <i class="fas fa-headset"></i> {{ $t('hero.btn_quote') }}
          </a>
        </div>

        <!-- Stats Counter -->
        <div class="hero-stats" data-aos="fade-up" data-aos-delay="800">
          <div class="stat-item">
            <div class="stat-number"><span class="counter" data-target="10">0</span>+</div>
            <div class="stat-label">{{ $t('hero.years_experience') }}</div>
          </div>
          <div class="stat-divider"></div>
          <div class="stat-item">
            <div class="stat-number"><span class="counter" data-target="50">0</span>+</div>
            <div class="stat-label">{{ $t('hero.projects_completed') }}</div>
          </div>
          <div class="stat-divider"></div>
          <div class="stat-item">
            <div class="stat-number"><span class="counter" data-target="100">0</span>%</div>
            <div class="stat-label">{{ $t('hero.client_satisfaction') }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div class="scroll-indicator">
      <span class="scroll-text">{{ $t('hero.scroll_text') }}</span>
      <div class="scroll-mouse">
        <div class="scroll-wheel"></div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()

// Background slides with construction and wiring images
const slides = ref([
  {
    image:
      'https://images.unsplash.com/photo-1504917595217-d4dc5ebe6122?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
    alt: 'Modern Building Construction',
  },
  {
    image:
      'https://images.unsplash.com/photo-1581091226033-d5c48150dbaa?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
    alt: 'Electrical Wiring Installation',
  },
  {
    image:
      'https://images.unsplash.com/photo-1581092160562-40aa08e7882a?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
    alt: 'Industrial Electrical Work',
  },
  {
    image:
      'https://images.unsplash.com/photo-1621905251189-08b45d6a2f2b?ixlib=rb-4.0.3&auto=format&fit=crop&w=2069&q=80',
    alt: 'Electrical Panels and Equipment',
  },
  {
    image:
      'https://images.unsplash.com/photo-1541888946425-d81bb19240f5?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
    alt: 'Skyscraper Construction',
  },
])

const currentSlide = ref(0)
let slideInterval = null

// Floating electrical icons
const floatingIcons = ref([
  { icon: 'fas fa-bolt', style: { top: '15%', left: '5%', animationDelay: '0s' } },
  { icon: 'fas fa-plug', style: { top: '70%', left: '10%', animationDelay: '2s' } },
  { icon: 'fas fa-microchip', style: { top: '25%', right: '8%', animationDelay: '1s' } },
  { icon: 'fas fa-charging-station', style: { bottom: '20%', right: '15%', animationDelay: '3s' } },
  { icon: 'fas fa-snowflake', style: { top: '45%', left: '85%', animationDelay: '1.5s' } },
  { icon: 'fas fa-wifi', style: { bottom: '35%', left: '20%', animationDelay: '2.5s' } },
  { icon: 'fas fa-camera', style: { top: '60%', right: '25%', animationDelay: '0.5s' } },
  { icon: 'fas fa-tools', style: { bottom: '10%', left: '45%', animationDelay: '3.5s' } },
])

// Dynamic text animation
const staticText = ref('')
const animatedText = ref('')
const textCycle = ref(0)
let textInterval = null

// Get text options based on current language
const getTextOptions = () => {
  return [
    t('hero.animated_excellence'),
    t('hero.animated_innovation'),
    t('hero.animated_reliability'),
    t('hero.animated_quality'),
    t('hero.animated_safety'),
  ]
}

// Update static text when language changes
const updateStaticText = () => {
  staticText.value = t('hero.static_text')
}

// Typewriter effect with dynamic text options
const startTypewriter = () => {
  // Clear existing interval
  if (textInterval) clearInterval(textInterval)

  const textOptions = getTextOptions()
  let currentIndex = 0
  let currentText = ''
  let isDeleting = false

  // Set initial text
  animatedText.value = textOptions[0]
  textCycle.value = 0

  textInterval = setInterval(() => {
    const fullText = textOptions[textCycle.value]

    if (!isDeleting) {
      currentText = fullText.substring(0, currentIndex + 1)
      currentIndex++

      if (currentIndex === fullText.length) {
        isDeleting = true
        setTimeout(() => {}, 2000)
      }
    } else {
      currentText = fullText.substring(0, currentIndex - 1)
      currentIndex--

      if (currentIndex === 0) {
        isDeleting = false
        textCycle.value = (textCycle.value + 1) % textOptions.length
      }
    }

    animatedText.value = currentText
  }, 150)
}

// Counter animation
const startCounters = () => {
  const counters = document.querySelectorAll('.counter')

  const animateCounter = (counter) => {
    const target = parseInt(counter.getAttribute('data-target'))
    let current = 0
    const increment = target / 50
    const updateCounter = () => {
      if (current < target) {
        current += increment
        counter.innerText = Math.ceil(current)
        setTimeout(updateCounter, 30)
      } else {
        counter.innerText = target
      }
    }
    updateCounter()
  }

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          animateCounter(entry.target)
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.5 },
  )

  counters.forEach((counter) => observer.observe(counter))
}

// Slideshow function
const startSlideshow = () => {
  slideInterval = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % slides.value.length
  }, 5000)
}

// Watch for language changes
watch(locale, () => {
  // Update static text
  updateStaticText()
  // Restart typewriter with new language
  startTypewriter()
})

onMounted(() => {
  updateStaticText()
  startSlideshow()
  startTypewriter()
  startCounters()
})

onUnmounted(() => {
  if (slideInterval) clearInterval(slideInterval)
  if (textInterval) clearInterval(textInterval)
})
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: #000;
}

/* Background Slideshow */
.hero-slideshow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.slide {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  opacity: 0;
  transition: opacity 1.5s cubic-bezier(0.4, 0, 0.2, 1);
  transform: scale(1.05);
}

.slide.active {
  opacity: 1;
  transform: scale(1);
}

/* Overlay with gradient */
.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    135deg,
    rgba(0, 0, 0, 0.85) 0%,
    rgba(0, 51, 102, 0.8) 50%,
    rgba(0, 0, 0, 0.85) 100%
  );
  z-index: 2;
}

/* Floating Elements */
.floating-elements {
  position: absolute;
  width: 100%;
  height: 100%;
  z-index: 3;
  pointer-events: none;
}

.floating-icon {
  position: absolute;
  font-size: 2rem;
  color: rgba(255, 102, 0, 0.3);
  animation: float 6s ease-in-out infinite;
  pointer-events: none;
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0px) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(10deg);
  }
}

/* Hero Content */
.container {
  position: relative;
  z-index: 4;
  width: 100%;
}

.hero-content {
  text-align: center;
  color: white;
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem;
}

/* Hero Badge */
.hero-badge {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.badge-pulse,
.badge-premium {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1.2rem;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 50px;
  font-size: 0.9rem;
  font-weight: 500;
  border: 1px solid rgba(255, 255, 255, 0.2);
  animation: pulse 2s infinite;
}

.badge-premium {
  background: linear-gradient(135deg, rgba(255, 102, 0, 0.8), rgba(255, 153, 0, 0.8));
  border: none;
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

/* Title Styles */
h1 {
  font-size: 4rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.title-line {
  display: block;
  font-size: 3rem;
  font-weight: 600;
  background: linear-gradient(135deg, #fff, #ffaa66);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.title-highlight {
  display: block;
  font-size: 5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #ff6600, #ffcc00);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 30px rgba(255, 102, 0, 0.3);
  animation: glow 2s ease-in-out infinite;
}

@keyframes glow {
  0%,
  100% {
    text-shadow: 0 0 20px rgba(255, 102, 0, 0.3);
  }
  50% {
    text-shadow: 0 0 40px rgba(255, 102, 0, 0.6);
  }
}

/* Dynamic Text */
.dynamic-text {
  font-size: 1.8rem;
  margin-bottom: 1.5rem;
  font-weight: 500;
}

.static-text {
  color: #ffaa66;
}

.animated-text {
  color: #ff6600;
  font-weight: 700;
  min-width: 200px;
  display: inline-block;
  text-align: left;
}

.cursor {
  color: #ff6600;
  animation: blink 1s infinite;
}

@keyframes blink {
  0%,
  50% {
    opacity: 1;
  }
  51%,
  100% {
    opacity: 0;
  }
}

/* Description */
.hero-description {
  font-size: 1.2rem;
  line-height: 1.8;
  margin-bottom: 2rem;
  color: rgba(255, 255, 255, 0.9);
  max-width: 700px;
  margin-left: auto;
  margin-right: auto;
}

/* Buttons */
.hero-buttons {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-bottom: 3rem;
}

.btn-primary-custom {
  position: relative;
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  border: none;
  padding: 1rem 2rem;
  font-weight: 600;
  font-size: 1.1rem;
  border-radius: 50px;
  transition: all 0.3s;
  overflow: hidden;
  z-index: 1;
}

.btn-primary-custom i {
  margin-right: 0.5rem;
}

.btn-overlay {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
  z-index: -1;
}

.btn-primary-custom:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(255, 102, 0, 0.4);
}

.btn-primary-custom:hover .btn-overlay {
  left: 100%;
}

.btn-outline-custom {
  background: transparent;
  border: 2px solid #ff6600;
  color: white;
  padding: 1rem 2rem;
  font-weight: 600;
  font-size: 1.1rem;
  border-radius: 50px;
  transition: all 0.3s;
}

.btn-outline-custom i {
  margin-right: 0.5rem;
}

.btn-outline-custom:hover {
  background: #ff6600;
  color: white;
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(255, 102, 0, 0.3);
}

/* Stats */
.hero-stats {
  display: flex;
  justify-content: center;
  gap: 3rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  margin-top: 1rem;
}

.stat-item {
  text-align: center;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 800;
  color: #ff6600;
}

.stat-label {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: rgba(255, 255, 255, 0.7);
}

.stat-divider {
  width: 2px;
  height: 50px;
  background: linear-gradient(to bottom, transparent, #ff6600, transparent);
}

/* Scroll Indicator */
.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 4;
  text-align: center;
  cursor: pointer;
  animation: bounce 2s infinite;
}

.scroll-text {
  display: block;
  font-size: 0.8rem;
  color: white;
  margin-bottom: 8px;
  letter-spacing: 1px;
}

.scroll-mouse {
  width: 26px;
  height: 42px;
  border: 2px solid white;
  border-radius: 20px;
  margin: 0 auto;
  position: relative;
}

.scroll-wheel {
  width: 4px;
  height: 8px;
  background: white;
  border-radius: 2px;
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  animation: scroll 2s infinite;
}

@keyframes scroll {
  0% {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
  100% {
    opacity: 0;
    transform: translateX(-50%) translateY(20px);
  }
}

@keyframes bounce {
  0%,
  100% {
    transform: translateX(-50%) translateY(0);
  }
  50% {
    transform: translateX(-50%) translateY(-10px);
  }
}

/* Responsive */
@media (max-width: 992px) {
  h1 {
    font-size: 3rem;
  }

  .title-line {
    font-size: 2rem;
  }

  .title-highlight {
    font-size: 3rem;
  }

  .dynamic-text {
    font-size: 1.4rem;
  }

  .hero-description {
    font-size: 1rem;
  }

  .hero-stats {
    gap: 1.5rem;
  }

  .stat-number {
    font-size: 2rem;
  }
}

@media (max-width: 768px) {
  h1 {
    font-size: 2.2rem;
  }

  .title-line {
    font-size: 1.5rem;
  }

  .title-highlight {
    font-size: 2rem;
  }

  .dynamic-text {
    font-size: 1.1rem;
  }

  .hero-buttons {
    flex-direction: column;
    align-items: center;
  }

  .btn-primary-custom,
  .btn-outline-custom {
    width: 100%;
    max-width: 250px;
  }

  .hero-stats {
    flex-direction: column;
    gap: 1rem;
  }

  .stat-divider {
    display: none;
  }

  .hero-badge {
    flex-direction: column;
    align-items: center;
  }
}
</style>
