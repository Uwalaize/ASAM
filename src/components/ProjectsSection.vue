<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <!-- Section Header -->
      <div class="section-header" data-aos="fade-up">
        <div class="section-badge"><i class="fas fa-trophy"></i> Our Portfolio</div>
        <h2 class="section-title">{{ $t('projects.title') }}</h2>
        <p class="section-subtitle">
          Discover our exceptional projects that showcase our expertise and commitment to excellence
        </p>
        <div class="section-divider">
          <span></span>
          <i class="fas fa-building"></i>
          <span></span>
        </div>
      </div>

      <!-- Projects Filter -->
      <div class="projects-filter" data-aos="fade-up" data-aos-delay="100">
        <button
          v-for="category in categories"
          :key="category"
          :class="['filter-btn', { active: activeCategory === category }]"
          @click="filterProjects(category)"
        >
          {{ category }}
        </button>
      </div>

      <!-- Projects Grid -->
      <div class="projects-grid">
        <div
          v-for="(project, index) in filteredProjects"
          :key="project.id"
          class="project-card-wrapper"
          data-aos="fade-up"
          :data-aos-delay="index * 100"
          @click="openProjectModal(project)"
        >
          <div class="project-card">
            <div class="project-image">
              <img :src="project.image" :alt="project.name" />
              <div class="project-overlay">
                <div class="overlay-content">
                  <i class="fas fa-search-plus"></i>
                  <span>View Details</span>
                </div>
              </div>
              <div class="project-category" :class="project.status.toLowerCase()">
                <i
                  class="fas"
                  :class="project.status === 'Completed' ? 'fa-check-circle' : 'fa-clock'"
                ></i>
                {{ project.status }}
              </div>
              <div class="project-value-badge">
                <i class="fas fa-tag"></i>
                {{ formatCurrency(project.value) }}
              </div>
            </div>
            <div class="project-info">
              <h3>{{ project.name }}</h3>
              <div class="project-meta">
                <span class="location">
                  <i class="fas fa-map-marker-alt"></i> {{ project.location }}
                </span>
                <span class="capacity">
                  <i class="fas fa-charging-station"></i> {{ project.capacity }}
                </span>
              </div>
              <div class="project-stats">
                <div class="stat">
                  <span class="stat-value">{{ project.year || '2024' }}</span>
                  <span class="stat-label">Year</span>
                </div>
                <div class="stat-divider"></div>
                <div class="stat">
                  <span class="stat-value">{{ formatDuration(project.duration || '12') }}</span>
                  <span class="stat-label">Duration</span>
                </div>
                <div class="stat-divider"></div>
                <div class="stat">
                  <span class="stat-value">{{ project.teamSize || '50' }}</span>
                  <span class="stat-label">Team Size</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- View All Button -->
      <div class="text-center mt-5" data-aos="fade-up">
        <router-link to="/projects" class="btn-view-all">
          <span>{{ $t('projects.view_all') }}</span>
          <i class="fas fa-arrow-right"></i>
        </router-link>
      </div>
    </div>

    <!-- Project Modal -->
    <div v-if="selectedProject" class="modal-overlay" @click="closeModal">
      <div class="modal-container" @click.stop>
        <button class="modal-close" @click="closeModal">
          <i class="fas fa-times"></i>
        </button>

        <div class="modal-content">
          <div class="modal-image">
            <img :src="selectedProject.image" :alt="selectedProject.name" />
            <div class="modal-image-overlay">
              <div class="modal-category">{{ selectedProject.status }}</div>
            </div>
          </div>

          <div class="modal-details">
            <h2 class="modal-title">{{ selectedProject.name }}</h2>
            <div class="modal-meta">
              <span><i class="fas fa-map-marker-alt"></i> {{ selectedProject.location }}</span>
              <span><i class="fas fa-charging-station"></i> {{ selectedProject.capacity }}</span>
              <span><i class="fas fa-calendar-alt"></i> {{ selectedProject.year || '2024' }}</span>
            </div>

            <div class="modal-value">
              <span class="value-label">Project Value</span>
              <span class="value-amount">{{ formatCurrency(selectedProject.value) }}</span>
            </div>

            <div class="modal-description">
              <h3><i class="fas fa-info-circle"></i> Project Description</h3>
              <p>{{ selectedProject.description || getProjectDescription(selectedProject) }}</p>
            </div>

            <div class="modal-specs">
              <h3><i class="fas fa-cog"></i> Technical Specifications</h3>
              <div class="specs-grid">
                <div class="spec-item">
                  <span class="spec-label">Project Type</span>
                  <span class="spec-value">{{
                    selectedProject.projectType || 'Electrical Installation'
                  }}</span>
                </div>
                <div class="spec-item">
                  <span class="spec-label">Duration</span>
                  <span class="spec-value">{{
                    formatDuration(selectedProject.duration || '12')
                  }}</span>
                </div>
                <div class="spec-item">
                  <span class="spec-label">Team Size</span>
                  <span class="spec-value">{{ selectedProject.teamSize || '50+' }} Engineers</span>
                </div>
                <div class="spec-item">
                  <span class="spec-label">Equipment Used</span>
                  <span class="spec-value">{{
                    selectedProject.equipment || 'VRF Systems, Panels, Cables'
                  }}</span>
                </div>
              </div>
            </div>

            <div class="modal-gallery" v-if="selectedProject.gallery">
              <h3><i class="fas fa-images"></i> Project Gallery</h3>
              <div class="gallery-grid">
                <div v-for="(img, idx) in selectedProject.gallery" :key="idx" class="gallery-item">
                  <img :src="img" :alt="`Gallery ${idx + 1}`" />
                </div>
              </div>
            </div>

            <div class="modal-actions">
              <a href="#contact" class="btn-inquire" @click="closeModal">
                <i class="fas fa-envelope"></i> Inquire About This Project
              </a>
              <button class="btn-share" @click="shareProject">
                <i class="fas fa-share-alt"></i> Share
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

// Categories for filtering
const categories = ref(['All', 'Commercial', 'Government', 'Industrial', 'Residential'])
const activeCategory = ref('All')

// Complete projects data with detailed information
const projects = ref([
  {
    id: 1,
    name: 'ZSSF Michenzani Mall',
    location: 'Zanzibar',
    value: 3372176860,
    capacity: '1400HP',
    status: 'Completed',
    category: 'Commercial',
    year: '2023',
    duration: '18',
    teamSize: 75,
    projectType: 'HVAC & Electrical',
    equipment: 'VRF Multi V 5, AHUs, Control Panels',
    image: '/images/projects/zssf-mall.jpg',
    gallery: [
      '/images/projects/zssf-mall-1.jpg',
      '/images/projects/zssf-mall-2.jpg',
      '/images/projects/zssf-mall-3.jpg',
    ],
    description:
      'Complete HVAC and electrical installation for the largest shopping mall in Zanzibar. Project included 1400HP VRF system, comprehensive electrical distribution, and advanced building management systems.',
  },
  {
    id: 2,
    name: 'SGR Stations',
    location: 'Dar-Moro',
    value: 1207521847,
    capacity: '400HP',
    status: 'Completed',
    category: 'Government',
    year: '2024',
    duration: '24',
    teamSize: 120,
    projectType: 'Railway Electrification',
    equipment: 'Transformers, Switchgears, Lighting Systems',
    image: '/images/projects/sgr-stations.jpg',
    gallery: ['/images/projects/sgr-1.jpg', '/images/projects/sgr-2.jpg'],
    description:
      'Electrification of Standard Gauge Railway stations from Dar es Salaam to Morogoro. Installation of high-voltage systems, backup power, and comprehensive lighting solutions.',
  },
  {
    id: 3,
    name: 'High Court',
    location: 'Zanzibar',
    value: 105020000,
    capacity: '350HP',
    status: 'Completed',
    category: 'Government',
    year: '2022',
    duration: '12',
    teamSize: 35,
    projectType: 'Electrical Installation',
    equipment: 'Panels, Cabling, Lighting, Backup Systems',
    image: '/images/projects/high-court.jpg',
    gallery: ['/images/projects/high-court-1.jpg', '/images/projects/high-court-2.jpg'],
    description:
      'Complete electrical infrastructure for the High Court building including power distribution, lighting, security systems, and backup power solutions.',
  },
  {
    id: 4,
    name: 'EWURA Head Office',
    location: 'Dodoma',
    value: 895732100,
    capacity: '300HP',
    status: 'Completed',
    category: 'Government',
    year: '2023',
    duration: '14',
    teamSize: 45,
    projectType: 'HVAC & Electrical',
    equipment: 'VRF Systems, BMS, Electrical Panels',
    image: '/images/projects/ewura.jpg',
    description:
      'HVAC and electrical systems installation for the Energy and Water Utilities Regulatory Authority headquarters in Dodoma.',
  },
  {
    id: 5,
    name: 'Vingunguti Abattoir',
    location: 'Dar es Salaam',
    value: 1254968990,
    capacity: '500HP',
    status: 'Completed',
    category: 'Industrial',
    year: '2023',
    duration: '20',
    teamSize: 85,
    projectType: 'Industrial Electrical',
    equipment: 'Industrial Panels, Motors, Control Systems',
    image: '/images/projects/vingunguti.jpg',
    description:
      'Industrial electrical installation for the modern abattoir facility including motor controls, refrigeration systems, and complete power distribution.',
  },
  {
    id: 6,
    name: 'Jakaya Kikwete Cardiac Institute',
    location: 'Dar es Salaam',
    value: 178303900,
    capacity: '150HP',
    status: 'Completed',
    category: 'Commercial',
    year: '2022',
    duration: '10',
    teamSize: 30,
    projectType: 'Medical Facility Electrical',
    equipment: 'Backup Systems, UPS, Critical Power Systems',
    image: '/images/projects/jakaya.jpg',
    description:
      'Specialized electrical installation for the cardiac institute including critical power systems, UPS, and medical equipment power supply.',
  },
])

const selectedProject = ref(null)
const modalOpen = ref(false)

// Filter projects based on active category
const filteredProjects = computed(() => {
  if (activeCategory.value === 'All') {
    return projects.value
  }
  return projects.value.filter((project) => project.category === activeCategory.value)
})

// Filter projects by category
const filterProjects = (category) => {
  activeCategory.value = category
}

// Open modal with project details
const openProjectModal = (project) => {
  selectedProject.value = project
  document.body.style.overflow = 'hidden'
}

// Close modal
const closeModal = () => {
  selectedProject.value = null
  document.body.style.overflow = ''
}

// Share project
const shareProject = () => {
  if (navigator.share) {
    navigator.share({
      title: selectedProject.value.name,
      text: `Check out this amazing project by ASAM Electrical: ${selectedProject.value.name}`,
      url: window.location.href,
    })
  } else {
    navigator.clipboard.writeText(window.location.href)
    alert('Link copied to clipboard!')
  }
}

// Helper functions
const formatCurrency = (value) => {
  return new Intl.NumberFormat('en-TZ', {
    style: 'currency',
    currency: 'TZS',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(value)
}

const formatDuration = (months) => {
  const years = Math.floor(months / 12)
  const remainingMonths = months % 12
  if (years > 0) {
    return `${years} yr${years > 1 ? 's' : ''} ${remainingMonths > 0 ? `${remainingMonths} mo` : ''}`
  }
  return `${months} months`
}

const getProjectDescription = (project) => {
  return `Complete ${project.projectType || 'electrical'} installation for ${project.name} in ${project.location}. The project was successfully completed with a team of ${project.teamSize} engineers and technicians, delivering exceptional quality and meeting all client requirements.`
}
</script>

<style scoped>
.projects-section {
  position: relative;
  padding: 100px 0;
  background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);
  overflow: hidden;
}

/* Section Header */
.section-header {
  text-align: center;
  margin-bottom: 50px;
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
}

.section-subtitle {
  font-size: 1.1rem;
  color: #666;
  max-width: 600px;
  margin: 0 auto 1.5rem;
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

/* Projects Filter */
.projects-filter {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 40px;
}

.filter-btn {
  padding: 0.6rem 1.5rem;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 50px;
  font-weight: 500;
  color: #666;
  cursor: pointer;
  transition: all 0.3s;
}

.filter-btn:hover,
.filter-btn.active {
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  border-color: #ff6600;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 102, 0, 0.3);
}

/* Projects Grid */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(380px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.project-card-wrapper {
  cursor: pointer;
  animation: fadeInUp 0.6s ease-out;
}

.project-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.project-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(255, 102, 0, 0.15);
}

/* Project Image */
.project-image {
  position: relative;
  overflow: hidden;
  aspect-ratio: 16/10;
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s;
}

.project-card:hover .project-image img {
  transform: scale(1.1);
}

.project-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 51, 102, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s;
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.overlay-content {
  text-align: center;
  color: white;
}

.overlay-content i {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  display: block;
}

.overlay-content span {
  font-size: 0.9rem;
  font-weight: 500;
}

.project-category {
  position: absolute;
  top: 15px;
  left: 15px;
  padding: 0.4rem 1rem;
  border-radius: 50px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(5px);
  color: white;
  z-index: 2;
}

.project-category.completed {
  background: rgba(40, 167, 69, 0.9);
}

.project-category.ongoing {
  background: rgba(255, 102, 0, 0.9);
}

.project-value-badge {
  position: absolute;
  bottom: 15px;
  right: 15px;
  background: rgba(255, 102, 0, 0.95);
  padding: 0.4rem 1rem;
  border-radius: 50px;
  font-size: 0.8rem;
  font-weight: 600;
  color: white;
  z-index: 2;
}

.project-value-badge i {
  margin-right: 0.3rem;
}

/* Project Info */
.project-info {
  padding: 1.5rem;
}

.project-info h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: #003366;
  margin-bottom: 0.5rem;
}

.project-meta {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
  font-size: 0.85rem;
  color: #666;
}

.project-meta i {
  color: #ff6600;
  margin-right: 0.3rem;
}

.project-stats {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 1rem;
  border-top: 1px solid #e0e0e0;
  margin-top: 0.5rem;
}

.stat {
  text-align: center;
  flex: 1;
}

.stat-value {
  display: block;
  font-size: 1rem;
  font-weight: 700;
  color: #ff6600;
}

.stat-label {
  font-size: 0.7rem;
  color: #999;
  text-transform: uppercase;
}

.stat-divider {
  width: 1px;
  height: 30px;
  background: #e0e0e0;
}

/* View All Button */
.btn-view-all {
  display: inline-flex;
  align-items: center;
  gap: 0.8rem;
  padding: 1rem 2rem;
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  color: white;
  text-decoration: none;
  border-radius: 50px;
  font-weight: 600;
  transition: all 0.3s;
  box-shadow: 0 5px 15px rgba(255, 102, 0, 0.3);
}

.btn-view-all:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(255, 102, 0, 0.4);
  color: white;
  gap: 1rem;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.85);
  backdrop-filter: blur(5px);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  animation: fadeIn 0.3s;
}

.modal-container {
  position: relative;
  max-width: 900px;
  width: 100%;
  max-height: 90vh;
  background: white;
  border-radius: 20px;
  overflow-y: auto;
  animation: slideUp 0.4s;
}

.modal-close {
  position: sticky;
  top: 10px;
  right: 10px;
  float: right;
  width: 40px;
  height: 40px;
  background: #ff6600;
  border: none;
  border-radius: 50%;
  color: white;
  cursor: pointer;
  z-index: 10;
  margin: 10px;
  transition: all 0.3s;
}

.modal-close:hover {
  transform: rotate(90deg);
  background: #ff5500;
}

.modal-content {
  padding: 0;
}

.modal-image {
  position: relative;
  height: 300px;
  overflow: hidden;
}

.modal-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.modal-image-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 2rem;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.7), transparent);
}

.modal-category {
  display: inline-block;
  background: #ff6600;
  padding: 0.3rem 1rem;
  border-radius: 50px;
  font-size: 0.8rem;
  font-weight: 600;
  color: white;
}

.modal-details {
  padding: 2rem;
}

.modal-title {
  font-size: 1.8rem;
  font-weight: 800;
  color: #003366;
  margin-bottom: 1rem;
}

.modal-meta {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
  margin-bottom: 1.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #e0e0e0;
}

.modal-meta span {
  color: #666;
  font-size: 0.9rem;
}

.modal-meta i {
  color: #ff6600;
  margin-right: 0.5rem;
}

.modal-value {
  background: linear-gradient(135deg, #f8f9fa, #fff);
  padding: 1rem;
  border-radius: 10px;
  margin-bottom: 1.5rem;
  text-align: center;
  border-left: 4px solid #ff6600;
}

.value-label {
  display: block;
  font-size: 0.8rem;
  color: #999;
  text-transform: uppercase;
  margin-bottom: 0.3rem;
}

.value-amount {
  display: block;
  font-size: 1.5rem;
  font-weight: 800;
  color: #ff6600;
}

.modal-description h3,
.modal-specs h3,
.modal-gallery h3 {
  font-size: 1.2rem;
  font-weight: 700;
  color: #003366;
  margin: 1.5rem 0 1rem;
}

.modal-description h3 i,
.modal-specs h3 i,
.modal-gallery h3 i {
  color: #ff6600;
  margin-right: 0.5rem;
}

.modal-description p {
  color: #666;
  line-height: 1.8;
}

.specs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.spec-item {
  background: #f8f9fa;
  padding: 0.8rem;
  border-radius: 8px;
}

.spec-label {
  display: block;
  font-size: 0.75rem;
  color: #999;
  margin-bottom: 0.3rem;
}

.spec-value {
  display: block;
  font-weight: 600;
  color: #003366;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}

.gallery-item {
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: 10px;
  cursor: pointer;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.gallery-item:hover img {
  transform: scale(1.1);
}

.modal-actions {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e0e0e0;
}

.btn-inquire,
.btn-share {
  padding: 0.8rem 1.5rem;
  border: none;
  border-radius: 50px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-inquire {
  background: linear-gradient(135deg, #ff6600, #ffaa33);
  color: white;
  flex: 1;
  justify-content: center;
}

.btn-inquire:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 102, 0, 0.3);
  color: white;
}

.btn-share {
  background: #f0f0f0;
  color: #666;
}

.btn-share:hover {
  background: #ff6600;
  color: white;
}

/* Animations */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slideUp {
  from {
    transform: translateY(50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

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

@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

/* Responsive */
@media (max-width: 992px) {
  .projects-grid {
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  }

  .modal-container {
    max-width: 95%;
  }
}

@media (max-width: 768px) {
  .projects-section {
    padding: 60px 0;
  }

  .section-title {
    font-size: 2rem;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .modal-meta {
    flex-direction: column;
    gap: 0.5rem;
  }

  .modal-actions {
    flex-direction: column;
  }

  .specs-grid {
    grid-template-columns: 1fr;
  }
}
</style>
