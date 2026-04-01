<template>
  <section id="services" class="py-5 bg-light">
    <div class="container">
      <h2 class="section-title">Our Services</h2>
      <div class="row g-4">
        <div class="col-md-4" v-for="service in services" :key="service.title">
          <div class="service-card" data-aos="fade-up">
            <div class="service-icon">
              <i :class="service.icon"></i>
            </div>
            <h3>{{ service.title }}</h3>
            <p>{{ service.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    title: 'Electrical Installation',
    icon: 'fas fa-bolt',
    description: 'Complete electrical wiring for residential, commercial, and industrial buildings with quality materials and professional installation.'
  },
  {
    title: 'Air Conditioning',
    icon: 'fas fa-snowflake',
    description: 'Supply, installation, and maintenance of all types of AC systems including VRF, split units, and central air conditioning.'
  },
  {
    title: 'Security Systems',
    icon: 'fas fa-shield-alt',
    description: 'CCTV installation, electrical fences, access control systems, and comprehensive security solutions.'
  },
  {
    title: 'Electrical Products',
    icon: 'fas fa-plug',
    description: 'Supply of transformers, panels, cables, and all electrical equipment with guaranteed quality.'
  },
  {
    title: 'Plumbing Services',
    icon: 'fas fa-wrench',
    description: 'Complete plumbing installation, repair, and maintenance services for all types of buildings.'
  },
  {
    title: 'ICT Solutions',
    icon: 'fas fa-network-wired',
    description: 'Network infrastructure, telecommunications, and IT solutions for modern businesses.'
  }
]
</script>