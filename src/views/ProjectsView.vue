<template>
  <div class="projects-page">
    <!-- Hero Section with Parallax -->
    <div class="page-hero">
      <div class="hero-background"></div>
      <div class="hero-overlay"></div>
      <div class="container">
        <div class="hero-content" data-aos="fade-up">
          <div class="hero-badge"><i class="fas fa-chart-line"></i> Our Portfolio</div>
          <h1 class="hero-title">{{ $t('projects.title') }}</h1>
          <p class="hero-subtitle">
            Discover our exceptional projects that showcase our expertise and commitment to
            excellence
          </p>
          <div class="hero-stats">
            <div class="stat">
              <span class="stat-number">{{ allProjects.length + ongoingProjects.length }}+</span>
              <span class="stat-label">Total Projects</span>
            </div>
            <div class="stat">
              <span class="stat-number">{{ allProjects.length }}</span>
              <span class="stat-label">Completed</span>
            </div>
            <div class="stat">
              <span class="stat-number">{{ ongoingProjects.length }}</span>
              <span class="stat-label">Ongoing</span>
            </div>
          </div>
        </div>
      </div>
      <div class="scroll-down">
        <i class="fas fa-chevron-down"></i>
      </div>
    </div>

    <!-- Filter Section -->
    <div class="filter-section">
      <div class="container">
        <div class="filter-wrapper" data-aos="fade-up">
          <button
            v-for="filter in filters"
            :key="filter"
            :class="['filter-btn', { active: activeFilter === filter }]"
            @click="activeFilter = filter"
          >
            <i :class="getFilterIcon(filter)"></i>
            {{ filter }}
          </button>
        </div>
      </div>
    </div>

    <div class="container py-5">
      <!-- Projects Grid -->
      <div class="projects-grid">
        <div
          v-for="(project, index) in filteredProjects"
          :key="project.id || project.name"
          class="project-card-wrapper"
          data-aos="fade-up"
          :data-aos-delay="index * 100"
          @click="openProjectModal(project)"
        >
          <div class="project-card">
            <div class="project-image">
              <img :src="project.image" :alt="project.name" @error="handleImageError" />
              <div class="project-overlay">
                <div class="overlay-content">
                  <i class="fas fa-search-plus"></i>
                  <span>View Details</span>
                </div>
              </div>
              <div class="project-badge" :class="project.status.toLowerCase()">
                <i
                  :class="project.status === 'Completed' ? 'fas fa-check-circle' : 'fas fa-clock'"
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
                <span><i class="fas fa-map-marker-alt"></i> {{ project.location }}</span>
                <span v-if="project.capacity"
                  ><i class="fas fa-charging-station"></i> {{ project.capacity }}</span
                >
                <span v-if="project.year"
                  ><i class="fas fa-calendar-alt"></i> {{ project.year }}</span
                >
              </div>
              <div class="project-progress" v-if="project.status === 'Ongoing'">
                <div class="progress-bar">
                  <div class="progress-fill" :style="{ width: project.progress || '65%' }"></div>
                </div>
                <span class="progress-text">{{ project.progress || '65%' }} Complete</span>
              </div>
              <div class="project-footer">
                <span class="project-category">{{ project.category || 'Electrical' }}</span>
                <span class="view-details"> View Details <i class="fas fa-arrow-right"></i> </span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- No Results -->
      <div v-if="filteredProjects.length === 0" class="no-results" data-aos="fade-up">
        <i class="fas fa-folder-open"></i>
        <h3>No Projects Found</h3>
        <p>Try selecting a different filter category</p>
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
              <div class="modal-category" :class="selectedProject.status.toLowerCase()">
                <i
                  :class="
                    selectedProject.status === 'Completed' ? 'fas fa-check-circle' : 'fas fa-clock'
                  "
                ></i>
                {{ selectedProject.status }}
              </div>
            </div>
          </div>

          <div class="modal-details">
            <h2 class="modal-title">{{ selectedProject.name }}</h2>
            <div class="modal-meta">
              <span><i class="fas fa-map-marker-alt"></i> {{ selectedProject.location }}</span>
              <span v-if="selectedProject.capacity"
                ><i class="fas fa-charging-station"></i> {{ selectedProject.capacity }}</span
              >
              <span v-if="selectedProject.year"
                ><i class="fas fa-calendar-alt"></i> {{ selectedProject.year }}</span
              >
            </div>

            <div class="modal-value">
              <span class="value-label">Project Value</span>
              <span class="value-amount">{{ formatCurrency(selectedProject.value) }}</span>
            </div>

            <div class="modal-description">
              <h3><i class="fas fa-info-circle"></i> Project Description</h3>
              <p>{{ selectedProject.description || getProjectDescription(selectedProject) }}</p>
            </div>

            <div class="modal-specs" v-if="selectedProject.specs || selectedProject.teamSize">
              <h3><i class="fas fa-cog"></i> Technical Specifications</h3>
              <div class="specs-grid">
                <div class="spec-item" v-if="selectedProject.projectType">
                  <span class="spec-label">Project Type</span>
                  <span class="spec-value">{{ selectedProject.projectType }}</span>
                </div>
                <div class="spec-item" v-if="selectedProject.duration">
                  <span class="spec-label">Duration</span>
                  <span class="spec-value">{{ selectedProject.duration }}</span>
                </div>
                <div class="spec-item" v-if="selectedProject.teamSize">
                  <span class="spec-label">Team Size</span>
                  <span class="spec-value">{{ selectedProject.teamSize }} Engineers</span>
                </div>
                <div class="spec-item" v-if="selectedProject.equipment">
                  <span class="spec-label">Equipment Used</span>
                  <span class="spec-value">{{ selectedProject.equipment }}</span>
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
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

// Filter options
const filters = ref([
  'All Projects',
  'Completed',
  'Ongoing',
  'Commercial',
  'Government',
  'Industrial',
])
const activeFilter = ref('All Projects')

// All projects data with detailed information
const allProjects = ref([
  {
    id: 1,
    name: 'ZSSF Michenzani Mall',
    location: 'Zanzibar',
    value: 3372176860,
    capacity: '1400HP',
    status: 'Completed',
    category: 'Commercial',
    year: '2023',
    duration: '18 months',
    teamSize: '75+',
    projectType: 'HVAC & Electrical',
    equipment: 'VRF Multi V 5, AHUs, Control Panels',
    image: '/images/projects/zssf-mall.jpg',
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
    duration: '24 months',
    teamSize: '120+',
    projectType: 'Railway Electrification',
    equipment: 'Transformers, Switchgears, Lighting Systems',
    image: '/images/projects/sgr-stations.jpg',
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
    duration: '12 months',
    teamSize: '35+',
    projectType: 'Electrical Installation',
    equipment: 'Panels, Cabling, Lighting, Backup Systems',
    image: '/images/projects/high-court.jpg',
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
    duration: '14 months',
    teamSize: '45+',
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
    duration: '20 months',
    teamSize: '85+',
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
    duration: '10 months',
    teamSize: '30+',
    projectType: 'Medical Facility Electrical',
    equipment: 'Backup Systems, UPS, Critical Power Systems',
    image: '/images/projects/jakaya.jpg',
    description:
      'Specialized electrical installation for the cardiac institute including critical power systems, UPS, and medical equipment power supply.',
  },
])

const ongoingProjects = ref([
  {
    id: 7,
    name: 'TBC Headquarters',
    location: 'Dar es Salaam',
    value: 3422000000,
    capacity: '600HP',
    status: 'Ongoing',
    category: 'Government',
    year: '2024',
    progress: '45%',
    duration: '24 months',
    teamSize: '95+',
    projectType: 'Complete Electrical & HVAC',
    equipment: 'VRF Systems, Control Panels, Backup Power',
    image: '/images/projects/tbc.jpg',
    description:
      'Complete electrical and HVAC installation for Tanzania Broadcasting Corporation headquarters. Project includes state-of-the-art VRF systems and comprehensive power distribution.',
  },
  {
    id: 8,
    name: 'Various Ministries at Mtumba',
    location: 'Dodoma',
    value: 9601238812.51,
    capacity: '1200HP',
    status: 'Ongoing',
    category: 'Government',
    year: '2024',
    progress: '60%',
    duration: '36 months',
    teamSize: '200+',
    projectType: 'Large Scale Electrical',
    equipment: 'Transformers, Panels, Cabling, BMS',
    image: '/images/projects/mtumba.jpg',
    description:
      'Massive government project involving complete electrical infrastructure for multiple ministry buildings in Mtumba, Dodoma.',
  },
  {
    id: 9,
    name: 'PSSSF Golden Jubilee Towers',
    location: 'Dar es Salaam',
    value: 3879742685.82,
    capacity: '800HP',
    status: 'Ongoing',
    category: 'Commercial',
    year: '2024',
    progress: '35%',
    duration: '30 months',
    teamSize: '150+',
    projectType: 'High-rise Electrical',
    equipment: 'High Voltage Systems, Elevator Systems, Fire Safety',
    image: '/images/projects/golden-jubilee.jpg',
    description:
      'Complete electrical installation for the iconic Golden Jubilee Towers, a landmark high-rise building in Dar es Salaam.',
  },
])

const selectedProject = ref(null)

// Combine all projects
const allCombinedProjects = computed(() => [...allProjects.value, ...ongoingProjects.value])

// Filter projects based on active filter
const filteredProjects = computed(() => {
  if (activeFilter.value === 'All Projects') {
    return allCombinedProjects.value
  }
  if (activeFilter.value === 'Completed') {
    return allProjects.value
  }
  if (activeFilter.value === 'Ongoing') {
    return ongoingProjects.value
  }
  return allCombinedProjects.value.filter((project) => project.category === activeFilter.value)
})

// Get filter icon
const getFilterIcon = (filter) => {
  const icons = {
    'All Projects': 'fas fa-th-large',
    Completed: 'fas fa-check-circle',
    Ongoing: 'fas fa-clock',
    Commercial: 'fas fa-store',
    Government: 'fas fa-landmark',
    Industrial: 'fas fa-industry',
  }
  return icons[filter] || 'fas fa-folder'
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

// Handle image error
const handleImageError = (event) => {
  event.target.src = 'https://via.placeholder.com/600x400?text=Project+Image'
}

// Get project description if not provided
const getProjectDescription = (project) => {
  return `Complete ${project.projectType || 'electrical'} installation for ${project.name} in ${project.location}. The project was successfully delivered with a team of dedicated engineers and technicians, ensuring exceptional quality and meeting all client requirements.`
}

// Format currency
const formatCurrency = (value) => {
  return new Intl.NumberFormat('en-TZ', {
    style: 'currency',
    currency: 'TZS',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  }).format(value)
}
</script>

<style scoped>
.projects-page {
  background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);
  min-height: 100vh;
}

/* Hero Section */
.page-hero {
  position: relative;
  min-height: 60vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  overflow: hidden;
  margin-top: 76px;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #003366, #0055aa);
  background-size: cover;
  background-position: center;
  transform: scale(1);
  animation: zoomBackground 20s ease-in-out infinite alternate;
}

@keyframes zoomBackground {
  0% {
    transform: scale(1);
  }
  100% {
    transform: scale(1.1);
  }
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(0, 51, 102, 0.85), rgba(0, 85, 170, 0.85));
}

.hero-content {
  position: relative;
  z-index: 2;
  color: white;
  padding: 4rem 2rem;
}

.hero-badge {
  display: inline-block;
  background: rgba(255, 102, 0, 0.9);
  padding: 0.5rem 1.2rem;
  border-radius: 50px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  animation: fadeInUp 0.8s;
}

.hero-subtitle {
  font-size: 1.2rem;
  max-width: 600px;
  margin: 0 auto 2rem;
  opacity: 0.9;
}

.hero-stats {
  display: flex;
  justify-content: center;
  gap: 3rem;
  margin-top: 2rem;
}

.hero-stats .stat {
  text-align: center;
}

.hero-stats .stat-number {
  display: block;
  font-size: 2rem;
  font-weight: 800;
  color: #ff6600;
}

.hero-stats .stat-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.scroll-down {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  color: white;
  font-size: 1.5rem;
  animation: bounce 2s infinite;
  cursor: pointer;
  z-index: 2;
}

/* Filter Section */
.filter-section {
  position: sticky;
  top: 76px;
  background: white;
  z-index: 10;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  padding: 1rem 0;
}

.filter-wrapper {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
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

.filter-btn i {
  margin-right: 0.5rem;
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
  margin: 40px 0;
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

.project-badge {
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

.project-badge.completed {
  background: rgba(40, 167, 69, 0.9);
}

.project-badge.ongoing {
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
  flex-wrap: wrap;
  margin-bottom: 1rem;
  font-size: 0.85rem;
  color: #666;
}

.project-meta i {
  color: #ff6600;
  margin-right: 0.3rem;
}

.project-progress {
  margin: 1rem 0;
}

.progress-bar {
  height: 6px;
  background: #e0e0e0;
  border-radius: 3px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #ff6600, #ffaa33);
  border-radius: 3px;
  transition: width 0.3s;
}

.progress-text {
  display: block;
  font-size: 0.7rem;
  color: #ff6600;
  margin-top: 0.3rem;
}

.project-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e0e0e0;
}

.project-category {
  font-size: 0.75rem;
  color: #ff6600;
  font-weight: 600;
  text-transform: uppercase;
}

.view-details {
  font-size: 0.8rem;
  color: #003366;
  font-weight: 500;
  transition: all 0.3s;
}

.view-details i {
  transition: transform 0.3s;
}

.project-card:hover .view-details {
  color: #ff6600;
}

.project-card:hover .view-details i {
  transform: translateX(5px);
}

/* No Results */
.no-results {
  text-align: center;
  padding: 4rem;
  color: #999;
}

.no-results i {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.no-results h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: #666;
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
  padding: 0.3rem 1rem;
  border-radius: 50px;
  font-size: 0.8rem;
  font-weight: 600;
  color: white;
}

.modal-category.completed {
  background: rgba(40, 167, 69, 0.9);
}

.modal-category.ongoing {
  background: rgba(255, 102, 0, 0.9);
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
.modal-specs h3 {
  font-size: 1.2rem;
  font-weight: 700;
  color: #003366;
  margin: 1.5rem 0 1rem;
}

.modal-description h3 i,
.modal-specs h3 i {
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
  .hero-title {
    font-size: 2.5rem;
  }

  .projects-grid {
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  }

  .modal-container {
    max-width: 95%;
  }
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }

  .hero-subtitle {
    font-size: 1rem;
  }

  .hero-stats {
    gap: 1.5rem;
  }

  .hero-stats .stat-number {
    font-size: 1.5rem;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .filter-wrapper {
    gap: 0.5rem;
  }

  .filter-btn {
    padding: 0.4rem 1rem;
    font-size: 0.8rem;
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
