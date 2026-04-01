<template>
  <section id="projects" class="py-5">
    <div class="container">
      <h2 class="section-title">Completed Projects</h2>
      <div class="row">
        <div class="col-md-6 col-lg-4" v-for="project in completedProjects" :key="project.name">
          <div class="project-card" data-aos="fade-up">
            <div class="project-img">
              <img :src="project.image" :alt="project.name">
              <div class="project-overlay">
                <span class="text-white">{{ project.status }}</span>
              </div>
            </div>
            <div class="project-info">
              <h4>{{ project.name }}</h4>
              <p class="text-muted">{{ project.location }}</p>
              <div class="project-value">{{ formatCurrency(project.value) }}</div>
              <small class="text-muted">Capacity: {{ project.capacity }}</small>
            </div>
          </div>
        </div>
      </div>
      
      <div class="text-center mt-4">
        <router-link to="/projects" class="btn btn-outline-primary">
          View All Projects
        </router-link>
      </div>
    </div>
  </section>
</template>

<script setup>
const completedProjects = [
  {
    name: 'ZSSF Michenzani Mall',
    location: 'Zanzibar',
    value: 3372176860,
    capacity: '1400HP',
    status: 'Completed',
    image: '/images/projects/zssf-mall.jpg'
  },
  {
    name: 'SGR Stations',
    location: 'Dar-Moro',
    value: 1207521847,
    capacity: '400HP',
    status: 'Completed',
    image: '/images/projects/sgr-stations.jpg'
  },
  {
    name: 'High Court',
    location: 'Zanzibar',
    value: 105020000,
    capacity: '350HP',
    status: 'Completed',
    image: '/images/projects/high-court.jpg'
  }
]

const formatCurrency = (value) => {
  return new Intl.NumberFormat('en-TZ', {
    style: 'currency',
    currency: 'TZS',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0
  }).format(value)
}
</script>