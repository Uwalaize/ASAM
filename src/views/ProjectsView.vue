<template>
  <div class="projects-page">
    <div class="page-header bg-primary text-white py-5 mt-5">
      <div class="container text-center">
        <h1>Our Projects</h1>
        <p>Completed and ongoing projects across Tanzania</p>
      </div>
    </div>
    
    <div class="container py-5">
      <h2 class="section-title">Completed Projects</h2>
      <div class="row">
        <div class="col-md-6 col-lg-4 mb-4" v-for="project in allProjects" :key="project.name">
          <div class="project-card">
            <div class="project-img">
              <img :src="project.image" :alt="project.name">
            </div>
            <div class="project-info">
              <h4>{{ project.name }}</h4>
              <p class="text-muted">{{ project.location }}</p>
              <div class="project-value">{{ formatCurrency(project.value) }}</div>
              <span class="badge" :class="project.status === 'Completed' ? 'bg-success' : 'bg-warning'">
                {{ project.status }}
              </span>
            </div>
          </div>
        </div>
      </div>
      
      <h2 class="section-title mt-5">Ongoing Projects</h2>
      <div class="row">
        <div class="col-md-6 col-lg-4 mb-4" v-for="project in ongoingProjects" :key="project.name">
          <div class="project-card">
            <div class="project-img">
              <img :src="project.image" :alt="project.name">
            </div>
            <div class="project-info">
              <h4>{{ project.name }}</h4>
              <p class="text-muted">{{ project.location }}</p>
              <div class="project-value">{{ formatCurrency(project.value) }}</div>
              <span class="badge bg-warning">{{ project.status }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const allProjects = [
  {
    name: 'ZSSF Michenzani Mall',
    location: 'Zanzibar',
    value: 3372176860,
    status: 'Completed',
    image: '/images/projects/zssf-mall.jpg'
  },
  {
    name: 'SGR Stations',
    location: 'Dar-Moro',
    value: 1207521847,
    status: 'Completed',
    image: '/images/projects/sgr-stations.jpg'
  },
  {
    name: 'High Court',
    location: 'Zanzibar',
    value: 105020000,
    status: 'Completed',
    image: '/images/projects/high-court.jpg'
  },
  {
    name: 'EWURA Head Office',
    location: 'Dodoma',
    value: 895732100,
    status: 'Completed',
    image: '/images/projects/ewura.jpg'
  },
  {
    name: 'Vingunguti Abattoir',
    location: 'Dar es Salaam',
    value: 1254968990,
    status: 'Completed',
    image: '/images/projects/vingunguti.jpg'
  },
  {
    name: 'Jakaya Kikwete Cardiac Institute',
    location: 'Dar es Salaam',
    value: 178303900,
    status: 'Completed',
    image: '/images/projects/jakaya.jpg'
  }
]

const ongoingProjects = [
  {
    name: 'TBC Headquarters',
    location: 'Dar es Salaam',
    value: 3422000000,
    status: 'Ongoing',
    image: '/images/projects/tbc.jpg'
  },
  {
    name: 'Various Ministries at Mtumba',
    location: 'Dodoma',
    value: 9601238812.51,
    status: 'Ongoing',
    image: '/images/projects/mtumba.jpg'
  },
  {
    name: 'PSSSF Golden Jubilee Towers',
    location: 'Dar es Salaam',
    value: 3879742685.82,
    status: 'Ongoing',
    image: '/images/projects/golden-jubilee.jpg'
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

<style scoped>
.page-header {
  background: linear-gradient(135deg, #003366, #0055aa);
  margin-top: 76px;
}

.badge {
  font-size: 0.9rem;
  padding: 0.5rem 1rem;
}
</style>