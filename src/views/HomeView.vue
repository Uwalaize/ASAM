<template>
  <main>
    <HeroSection />
    <ServicesSection />
    <ProjectsSection />
    <ProductsSection />
    <CertificationsSection />
    <ContactSection />
  </main>
</template>

<script setup>
import HeroSection from '../components/HeroSection.vue'
import ServicesSection from '../components/ServicesSection.vue'
import ProjectsSection from '../components/ProjectsSection.vue'
import ProductsSection from '../components/ProductsSection.vue'
import CertificationsSection from '../components/CertificationsSection.vue'
import ContactSection from '../components/ContactSection.vue'

// For animations
import AOS from 'aos'
import { onMounted } from 'vue'

onMounted(() => {
  AOS.init({
    duration: 1000,
    once: true,
    offset: 100
  })
})
</script>