<template>
  <div class="language-switcher">
    <button
      @click="changeLanguage('en')"
      :class="['lang-btn', { active: currentLocale === 'en' }]"
      aria-label="English"
    >
      <img src="/images/flags/us.png" alt="English" class="flag-icon" />
      <span>EN</span>
    </button>
    <button
      @click="changeLanguage('sw')"
      :class="['lang-btn', { active: currentLocale === 'sw' }]"
      aria-label="Kiswahili"
    >
      <img src="/images/flags/tz.png" alt="Kiswahili" class="flag-icon" />
      <span>SW</span>
    </button>
  </div>
</template>

<script setup>
import { useI18n } from 'vue-i18n'
import { computed } from 'vue'

const { locale, t } = useI18n()

const currentLocale = computed(() => locale.value)

const changeLanguage = (lang) => {
  locale.value = lang
  localStorage.setItem('language', lang)
  // Optional: Reload page to refresh all components
  // window.location.reload()
}
</script>

<style scoped>
.language-switcher {
  display: flex;
  gap: 0.5rem;
  margin-left: 1rem;
}

.lang-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 0.4rem 0.8rem;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.3rem;
  transition: all 0.3s;
  font-size: 0.85rem;
  font-weight: 500;
}

.lang-btn:hover {
  background: rgba(255, 102, 0, 0.8);
  border-color: #ff6600;
}

.lang-btn.active {
  background: #ff6600;
  border-color: #ff6600;
}

.flag-icon {
  width: 20px;
  height: 15px;
  object-fit: cover;
  border-radius: 2px;
}

/* Responsive */
@media (max-width: 768px) {
  .lang-btn span {
    display: none;
  }

  .lang-btn {
    padding: 0.4rem 0.6rem;
  }

  .flag-icon {
    width: 24px;
    height: 18px;
  }
}
</style>
