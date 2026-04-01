<template>
  <section id="services" class="services-section">
    <div class="container">
      <!-- Section Header with Animation -->
      <div class="section-header" data-aos="fade-up">
        <div class="section-badge"><i class="fas fa-cogs"></i> What We Offer</div>
        <h2 class="section-title">{{ $t('services.title') }}</h2>
        <p class="section-subtitle">
          Comprehensive electrical solutions tailored to meet your specific needs with excellence
          and precision
        </p>
        <div class="section-divider">
          <span></span>
          <i class="fas fa-bolt"></i>
          <span></span>
        </div>
      </div>

      <!-- Services Grid with Enhanced Cards -->
      <div class="services-grid">
        <div
          class="service-card-wrapper"
          v-for="(service, index) in services"
          :key="service.key"
          data-aos="fade-up"
          :data-aos-delay="index * 100"
        >
          <div class="service-card">
            <div class="card-glow"></div>
            <div class="card-icon">
              <div class="icon-bg">
                <i :class="service.icon"></i>
              </div>
              <div class="icon-pulse"></div>
            </div>
            <h3>{{ $t(`services.${service.key}.title`) }}</h3>
            <p>{{ $t(`services.${service.key}.description`) }}</p>
            <div class="card-footer">
              <router-link to="/contact" class="learn-more">
                Learn More <i class="fas fa-arrow-right"></i>
              </router-link>
            </div>
          </div>
        </div>
      </div>

      <!-- CEO Profile Section -->
      <div class="ceo-section" data-aos="fade-up" data-aos-delay="300">
        <div class="ceo-container">
          <div class="ceo-image-wrapper">
            <div class="ceo-image-border">
              <div class="ceo-image-glow"></div>
              <img
                src="/images/ceo/ceo1.jpeg"
                alt="Eng. Salum Haji Ali"
                class="ceo-image"
                @error="handleImageError"
              />
            </div>
            <div class="ceo-badge">
              <i class="fas fa-crown"></i>
            </div>
          </div>

          <div class="ceo-content">
            <div class="ceo-header">
              <span class="ceo-title-badge">LEADERSHIP</span>
              <h3 class="ceo-name">Eng. Salum Haji Ali</h3>
              <p class="ceo-position">Professional Service Engineer | Electrical & MM Engineer</p>
            </div>

            <div class="ceo-quote">
              <i class="fas fa-quote-left quote-icon"></i>
              <p class="quote-text">
                "Our commitment to excellence drives us to deliver innovative electrical solutions
                that power Tanzania's growth. With over a decade of experience, we ensure every
                project meets the highest standards of quality and safety."
              </p>
              <i class="fas fa-quote-right quote-icon"></i>
            </div>

            <div class="ceo-stats">
              <div class="stat">
                <span class="stat-number">12+</span>
                <span class="stat-label">Years Experience</span>
              </div>
              <div class="stat">
                <span class="stat-number">50+</span>
                <span class="stat-label">Projects Led</span>
              </div>
              <div class="stat">
                <span class="stat-number">100%</span>
                <span class="stat-label">Commitment</span>
              </div>
            </div>

            <div class="ceo-social">
              <a href="#" class="social-link" aria-label="LinkedIn">
                <i class="fab fa-linkedin-in"></i>
              </a>
              <a href="#" class="social-link" aria-label="Email">
                <i class="fas fa-envelope"></i>
              </a>
              <a href="#" class="social-link" aria-label="Phone">
                <i class="fas fa-phone-alt"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const services = [
  { key: 'electrical_installation', icon: 'fas fa-bolt' },
  { key: 'air_conditioning', icon: 'fas fa-snowflake' },
  { key: 'security_systems', icon: 'fas fa-shield-alt' },
  { key: 'electrical_products', icon: 'fas fa-plug' },
  { key: 'plumbing_services', icon: 'fas fa-wrench' },
  { key: 'ict_solutions', icon: 'fas fa-network-wired' },
]

const handleImageError = (event) => {
  event.target.src = 'https://via.placeholder.com/300x300?text=CEO+Photo'
}
</script>

<style scoped>
.services-section {
  position: relative;
  padding: 100px 0;
  background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);
  overflow: hidden;
}

/* Animated Background */
.services-section::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 102, 0, 0.03) 0%, transparent 70%);
  animation: rotate 20s linear infinite;
  pointer-events: none;
}

@keyframes rotate {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

/* Section Header */
.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-badge {
  display: inline-block;
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  color: white;
  padding: 0.5rem 1.2rem;
  border-radius: 50px;
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 1rem;
  box-shadow: 0 5px 15px rgba(255, 102, 0, 0.3);
}

.section-badge i {
  margin-right: 0.5rem;
}

.section-title {
  font-size: 2.8rem;
  font-weight: 800;
  color: #003366;
  margin-bottom: 1rem;
  position: relative;
  display: inline-block;
}

.section-subtitle {
  font-size: 1.1rem;
  color: #666;
  max-width: 600px;
  margin: 0 auto 1.5rem;
  line-height: 1.6;
}

.section-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
}

.section-divider span {
  width: 60px;
  height: 2px;
  background: linear-gradient(90deg, transparent, #ff6600, transparent);
}

.section-divider i {
  color: #ff6600;
  font-size: 1.2rem;
  animation: pulse 2s infinite;
}

/* Services Grid */
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-bottom: 80px;
}

.service-card-wrapper {
  perspective: 1000px;
}

.service-card {
  position: relative;
  background: white;
  padding: 2.5rem 2rem;
  border-radius: 20px;
  text-align: center;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
  overflow: hidden;
  cursor: pointer;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.service-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 20px 40px rgba(255, 102, 0, 0.15);
}

.card-glow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(255, 102, 0, 0.05), rgba(0, 51, 102, 0.05));
  opacity: 0;
  transition: opacity 0.4s;
  pointer-events: none;
}

.service-card:hover .card-glow {
  opacity: 1;
}

/* Card Icon */
.card-icon {
  position: relative;
  margin-bottom: 1.5rem;
  display: inline-block;
}

.icon-bg {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
  position: relative;
  z-index: 2;
  transition: all 0.3s;
}

.icon-bg i {
  font-size: 2.5rem;
  color: white;
}

.icon-pulse {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80px;
  height: 80px;
  background: rgba(255, 102, 0, 0.4);
  border-radius: 50%;
  animation: pulse-ring 2s infinite;
  z-index: 1;
}

@keyframes pulse-ring {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.5;
  }
  100% {
    transform: translate(-50%, -50%) scale(1.5);
    opacity: 0;
  }
}

.service-card:hover .icon-bg {
  transform: scale(1.1);
}

.service-card h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #003366;
  margin-bottom: 1rem;
  transition: color 0.3s;
}

.service-card:hover h3 {
  color: #ff6600;
}

.service-card p {
  color: #666;
  line-height: 1.6;
  margin-bottom: 1.5rem;
  flex-grow: 1;
}

.card-footer {
  margin-top: auto;
}

.learn-more {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: #ff6600;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s;
}

.learn-more i {
  transition: transform 0.3s;
}

.learn-more:hover {
  gap: 0.8rem;
  color: #ff5500;
}

.learn-more:hover i {
  transform: translateX(5px);
}

/* CEO Section */
.ceo-section {
  margin-top: 60px;
  padding-top: 40px;
  position: relative;
}

.ceo-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #ff6600, #ffaa33, #ff6600, transparent);
  border-radius: 3px;
}

.ceo-container {
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 50px;
  align-items: center;
  background: linear-gradient(135deg, #ffffff, #f8f9fa);
  border-radius: 30px;
  padding: 40px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.05);
  position: relative;
  overflow: hidden;
}

.ceo-container::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(255, 102, 0, 0.03), transparent);
  border-radius: 50%;
}

/* CEO Image */
.ceo-image-wrapper {
  position: relative;
  text-align: center;
}

.ceo-image-border {
  position: relative;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  background: linear-gradient(135deg, #ff6600, #ffaa33, #ff6600);
  padding: 5px;
  /* animation: borderRotate 3s linear infinite; */
}

@keyframes borderRotate {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.ceo-image-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(255, 102, 0, 0.3), transparent);
  border-radius: 50%;
  animation: glowPulse 2s infinite;
  pointer-events: none;
}

@keyframes glowPulse {
  0%,
  100% {
    opacity: 0.5;
    transform: translate(-50%, -50%) scale(1);
  }
  50% {
    opacity: 1;
    transform: translate(-50%, -50%) scale(1.1);
  }
}

.ceo-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  background: #003366;
  position: relative;
  z-index: 2;
}

.ceo-badge {
  position: absolute;
  bottom: 10px;
  right: 10px;
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1.5rem;
  animation: bounce 2s infinite;
  z-index: 3;
}

@keyframes bounce {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-5px);
  }
}

/* CEO Content */
.ceo-content {
  text-align: left;
}

.ceo-header {
  margin-bottom: 1.5rem;
}

.ceo-title-badge {
  display: inline-block;
  background: rgba(255, 102, 0, 0.1);
  color: #ff6600;
  padding: 0.3rem 1rem;
  border-radius: 50px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 1px;
  margin-bottom: 1rem;
}

.ceo-name {
  font-size: 2rem;
  font-weight: 800;
  color: #003366;
  margin-bottom: 0.5rem;
}

.ceo-position {
  font-size: 1rem;
  color: #ff6600;
  font-weight: 500;
  letter-spacing: 1px;
}

/* Quote */
.ceo-quote {
  position: relative;
  background: rgba(255, 102, 0, 0.05);
  padding: 1.5rem;
  border-radius: 20px;
  margin: 1.5rem 0;
  border-left: 4px solid #ff6600;
}

.quote-icon {
  color: #ff6600;
  font-size: 1.2rem;
  opacity: 0.5;
}

.quote-text {
  font-size: 1rem;
  line-height: 1.8;
  color: #555;
  margin: 0.5rem 0;
  font-style: italic;
}

/* CEO Stats */
.ceo-stats {
  display: flex;
  gap: 2rem;
  margin: 1.5rem 0;
  flex-wrap: wrap;
}

.stat {
  text-align: center;
}

.stat-number {
  display: block;
  font-size: 1.5rem;
  font-weight: 800;
  color: #ff6600;
}

.stat-label {
  font-size: 0.8rem;
  color: #666;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Social Links */
.ceo-social {
  display: flex;
  gap: 1rem;
  margin-top: 1.5rem;
}

.social-link {
  width: 40px;
  height: 40px;
  background: #f0f0f0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #003366;
  transition: all 0.3s;
  text-decoration: none;
}

.social-link:hover {
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  color: white;
  transform: translateY(-3px);
}

/* Responsive Design */
@media (max-width: 992px) {
  .services-section {
    padding: 70px 0;
  }

  .section-title {
    font-size: 2.2rem;
  }

  .services-grid {
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
  }

  .ceo-container {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 30px;
  }

  .ceo-content {
    text-align: center;
  }

  .ceo-stats {
    justify-content: center;
  }

  .ceo-social {
    justify-content: center;
  }

  .ceo-quote {
    text-align: left;
  }
}

@media (max-width: 768px) {
  .services-section {
    padding: 50px 0;
  }

  .section-title {
    font-size: 1.8rem;
  }

  .section-subtitle {
    font-size: 1rem;
    padding: 0 1rem;
  }

  .services-grid {
    grid-template-columns: 1fr;
  }

  .service-card {
    padding: 2rem 1.5rem;
  }

  .ceo-image-border {
    width: 220px;
    height: 220px;
    margin: 0 auto;
  }

  .ceo-name {
    font-size: 1.5rem;
  }

  .ceo-badge {
    width: 40px;
    height: 40px;
    font-size: 1.2rem;
  }
}

/* Animation for AOS */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
